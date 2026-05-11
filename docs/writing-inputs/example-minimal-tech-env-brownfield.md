# 기술 환경: 반품 및 환불 모듈 — OrderFlow 플랫폼

> **브라운필드(Brownfield) 프로젝트.** 기존 스택이 베이스라인입니다. 새로운 코드는 수립된 패턴에 맞춰야 합니다. 아래 나열되지 않은 선택 사항에 대해서는 기존 코드베이스를 따르십시오. 정당한 사유 없이 새로운 패턴을 도입하지 마십시오.

---

## 기존 스택 (유지 필수)

| 레이어 | 현재 기술 | 버전 | 참고 사항 |
| :--- | :--- | :--- | :--- |
| 언어 | TypeScript | 5.x | Strict 모드. JavaScript 파일을 도입하지 마십시오. |
| 런타임 | Node.js | 20.x LTS | |
| API 프레임워크 | Express | 4.x | 모든 기존 서비스는 Express를 사용함. Fastify나 Koa를 도입하지 마십시오. |
| 데이터베이스 | PostgreSQL | 15 | pg 및 node-postgres 사용. ORM 없음 — 타입 정의된 쿼리 헬퍼가 포함된 raw SQL 사용. |
| 인프라 | AWS ECS Fargate | — | 서비스는 Docker 컨테이너로 배포됨. 모든 인프라에 CDK 사용. |
| 메시지 버스 | Amazon SQS | — | 비동기 이메일 발송을 위해 notification-service에서 사용함. |
| 인증 | AWS Cognito | — | API Gateway에서 JWT 토큰 검증. 새로운 인증 레이어를 구축하지 마십시오. |
| 패키지 매니저 | npm | 10.x | yarn이나 pnpm을 도입하지 마십시오. |
| 테스트 프레임워크 | Jest | 29.x | ts-jest 사용. 모든 테스트는 소스 옆의 `__tests__/`에 위치. |
| 린터 / 포맷터 | ESLint + Prettier | — | 설정 파일은 저장소 루트에 있음. 이를 수정하지 마십시오. |

---

## 추가할 사항 (이 모듈을 위한 신규 항목)

- `order-service`와 동일한 구조를 따르는 새로운 `returns-service`
- 새로운 PostgreSQL 테이블: `return_requests`, `return_items`, `return_status_history`
- 고객 반품 폼 및 운영 대시보드를 위한 새로운 React 컴포넌트
- 이러한 추가 사항들은 기존 테이블이나 서비스 계약을 수정해서는 안 됩니다.

---

## 변경 없이 유지할 사항

- `order-service`, `payment-service`, `notification-service` — 이 서비스들을 수정하지 마십시오.
- 기존 PostgreSQL 테이블 — 추가 마이그레이션만 허용(새 테이블 생성, 새 테이블에 새 컬럼 추가).
- `notification-service` API 계약 — 문서화된 대로 호출하며 확장하지 마십시오.
- 기존 CDK 스택 — `returns-service`를 위한 새 스택을 추가하고 기존 스택은 편집하지 마십시오.
- 프론트엔드 디자인 시스템 컴포넌트 — 기존 컴포넌트를 사용하고 대체품을 만들지 마십시오.

---

## 제거할 사항 / 도입 금지 사항

| 금지 항목 | 이유 | 대신 사용할 것 |
| :--- | :--- | :--- |
| ORM (TypeORM, Prisma, Sequelize) | 기존 코드베이스는 타입 헬퍼가 포함된 raw SQL을 사용함. ORM 도입은 일관성을 해침. | 기존 패턴에 맞춰 타입 정의된 쿼리 함수와 node-postgres 사용 |
| Axios | 프로젝트는 네이티브 fetch(Node 20 내장)를 사용함. | fetch |
| 새로운 CSS 프레임워크 | 기존 프론트엔드는 Tailwind CSS를 사용함. | Tailwind CSS, 기존 디자인 시스템 컴포넌트 |
| 새로운 상태 관리 라이브러리 | 기존 프론트엔드는 React Context + useReducer를 사용함. | React Context + useReducer |
| 새로운 테스트 러너 (Vitest, Mocha) | 프로젝트 전체에서 Jest를 사용함. | Jest |
| 별도의 인증 서비스 또는 미들웨어 | 인증은 API Gateway에서 Cognito JWT를 통해 처리됨. | 다른 서비스와 마찬가지로 Authorization 헤더로 전달된 JWT 검증 |

---

## 보안 기본 사항

- 인증: API Gateway에서 검증된 Cognito JWT. 서비스는 `x-user-id` 및 `x-user-role` 헤더를 수신함 — 이를 신뢰하고 서비스 내에서 JWT를 재검증하지 마십시오.
- 인가: 운영 대시보드 엔드포인트는 `role === 'operations'`를 요구함 — 이 헤더를 확인하십시오.
- 입력 검증: 처리 전 Zod 스키마를 사용하여 모든 요청 본문을 검증하십시오.
- PII: 반품 요청에는 고객 이름과 주소가 포함됨 — 이 필드들을 로그에 남기지 마십시오.
- 비밀 정보: 기존 서비스와 동일하게 AWS Secrets Manager를 통해 데이터베이스 자격 증명 및 서비스 URL을 관리하십시오.

---

## 예제 코드 패턴

기존 코드베이스의 다음 패턴을 따르십시오. 대안을 발명하지 마십시오.

**서비스 엔드포인트 (Express 라우트 핸들러):**

```typescript
import { Router, Request, Response } from 'express';
import { z } from 'zod';
import { createReturnRequest } from '../domain/returns';
import { AppError } from '../errors';

const router = Router();

const CreateReturnSchema = z.object({
  orderId: z.string().uuid(),
  items: z.array(z.object({ orderItemId: z.string().uuid(), reason: z.string().min(1) })).min(1),
});

router.post('/returns', async (req: Request, res: Response) => {
  const parsed = CreateReturnSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({ error: 'VALIDATION_ERROR', details: parsed.error.flatten() });
  }
  try {
    const result = await createReturnRequest(parsed.data, req.headers['x-user-id'] as string);
    return res.status(201).json(result);
  } catch (err) {
    if (err instanceof AppError) {
      return res.status(err.statusCode).json({ error: err.code, message: err.message });
    }
    throw err;
  }
});

export default router;
```

**데이터베이스 쿼리 함수:**

```typescript
import { pool } from '../db/pool';

export interface ReturnRequest {
  id: string;
  orderId: string;
  customerId: string;
  status: 'submitted' | 'approved' | 'rejected' | 'refunded';
  createdAt: Date;
}

export async function getReturnRequestById(id: string): Promise<ReturnRequest | null> {
  const { rows } = await pool.query<ReturnRequest>(
    'SELECT id, order_id AS "orderId", customer_id AS "customerId", status, created_at AS "createdAt" FROM return_requests WHERE id = $1',
    [id]
  );
  return rows[0] ?? null;
}
```

**Jest 테스트:**

```typescript
import { getReturnRequestById } from '../db/return-requests';
import { pool } from '../db/pool';

jest.mock('../db/pool');
const mockQuery = pool.query as jest.Mock;

describe('getReturnRequestById', () => {
  it('요청을 찾았을 때 반환해야 함', async () => {
    mockQuery.mockResolvedValueOnce({ rows: [{ id: 'abc', orderId: '123', status: 'submitted' }] });
    const result = await getReturnRequestById('abc');
    expect(result?.id).toBe('abc');
  });

  it('요청을 찾지 못했을 때 null을 반환해야 함', async () => {
    mockQuery.mockResolvedValueOnce({ rows: [] });
    const result = await getReturnRequestById('missing');
    expect(result).toBeNull();
  });
});
```
