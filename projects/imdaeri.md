# 🏢 건물 임대관리 시스템 (IMDAERI)

Node.js + React + SQLite 기반의 건물 임대관리 웹 애플리케이션입니다.

## 📋 주요 기능

- **건물 관리**: 건물 등록, 수정, 삭제
- **호실 관리**: 호실 등록, 상태 관리 (공실/입주/수리중)
- **계약 관리**: 임대차 계약 등록 및 관리
- **월세 관리**: 월세 납입 내역 기록 및 추적
- **수리 내역**: 수리 요청 및 처리 내역 관리
- **옵션 관리**: TV, 냉장고, 에어컨 등 옵션 관리
- **수리기사 관리**: 수리기사 정보 관리
- **부동산 관리**: 거래 부동산 정보 관리

## 🛠 기술 스택

### 백엔드

- Node.js + Express
- Sequelize ORM
- SQLite / MySQL / PostgreSQL (플러그인 방식 전환 가능)

### 프론트엔드

- React 18
- React Router
- Axios

## 🚀 설치 및 실행

### 1. 환경 설정

프로젝트 루트에 `.env` 파일을 생성하세요:

```env
# 데이터베이스 설정
# DB_TYPE: sqlite | mysql | postgres
DB_TYPE=sqlite

# SQLite 설정 (DB_TYPE=sqlite 일 때)
DB_SQLITE_PATH=./database.sqlite

# MySQL 설정 (DB_TYPE=mysql 일 때)
# DB_HOST=localhost
# DB_PORT=3306
# DB_NAME=imdaeri
# DB_USER=root
# DB_PASSWORD=yourpassword

# PostgreSQL 설정 (DB_TYPE=postgres 일 때)
# DB_HOST=localhost
# DB_PORT=5432
# DB_NAME=imdaeri
# DB_USER=postgres
# DB_PASSWORD=yourpassword

# 서버 설정
PORT=5000
NODE_ENV=development

# 프론트엔드 설정
CLIENT_URL=http://localhost:3000
```

### 2. 의존성 설치

```bash
# 모든 의존성 설치 (서버 + 클라이언트)
npm run install:all

# 또는 개별 설치
npm install
cd client && npm install
```

### 3. 실행

```bash
# 개발 모드 (서버 + 클라이언트 동시 실행)
npm run dev

# 서버만 실행
npm run server

# 클라이언트만 실행
npm run client
```

### 4. 접속

- 프론트엔드: http://localhost:3000
- 백엔드 API: http://localhost:5000/api

## 📁 프로젝트 구조

```
imdaeri/
├── server/                    # 백엔드
│   ├── config/
│   │   └── database.js       # DB 연결 설정 (RDBMS 전환 가능)
│   ├── models/
│   │   └── index.js          # Sequelize 모델 정의
│   ├── routes/
│   │   ├── auth.js           # 인증 API
│   │   ├── buildings.js      # 건물 API
│   │   ├── rooms.js          # 호실 API
│   │   ├── contracts.js      # 계약 API
│   │   ├── rentPayments.js   # 월세 납입 API
│   │   ├── maintenances.js   # 수리 내역 API
│   │   ├── options.js        # 옵션 API
│   │   ├── technicians.js    # 수리기사 API
│   │   ├── realEstates.js    # 부동산 API
│   │   └── admin.js          # 관리자 API
│   └── index.js              # 서버 진입점
├── client/                    # 프론트엔드
│   ├── public/
│   │   └── index.html
│   └── src/
│       ├── components/
│       │   └── Layout.js     # 레이아웃 컴포넌트
│       ├── pages/
│       │   ├── Dashboard.js     # 대시보드
│       │   ├── Buildings.js     # 건물관리
│       │   ├── Rooms.js         # 호실관리
│       │   ├── Contracts.js     # 계약관리
│       │   ├── RentPayments.js  # 월세관리
│       │   ├── Maintenances.js  # 수리내역
│       │   ├── Options.js       # 옵션관리
│       │   ├── Technicians.js   # 기사관리
│       │   └── RealEstates.js   # 부동산관리
│       ├── services/
│       │   └── api.js        # API 서비스
│       ├── App.js
│       └── index.js
├── .env                       # 환경설정 (직접 생성 필요)
├── env.config.example.js      # 환경설정 예시
└── package.json
```

## 🔌 데이터베이스 전환

`.env` 파일의 `DB_TYPE`을 변경하여 다른 데이터베이스로 전환할 수 있습니다:

### SQLite (기본값)

```env
DB_TYPE=sqlite
DB_SQLITE_PATH=./database.sqlite
```

### MySQL

```env
DB_TYPE=mysql
DB_HOST=localhost
DB_PORT=3306
DB_NAME=imdaeri
DB_USER=root
DB_PASSWORD=yourpassword
```

### PostgreSQL

```env
DB_TYPE=postgres
DB_HOST=localhost
DB_PORT=5432
DB_NAME=imdaeri
DB_USER=postgres
DB_PASSWORD=yourpassword
```

## 📡 API 엔드포인트

| Method | Endpoint                       | 설명             |
| ------ | ------------------------------ | ---------------- |
| GET    | /api/buildings                 | 건물 목록 조회   |
| POST   | /api/buildings                 | 건물 등록        |
| GET    | /api/rooms                     | 호실 목록 조회   |
| POST   | /api/rooms                     | 호실 등록        |
| GET    | /api/contracts                 | 계약 목록 조회   |
| POST   | /api/contracts                 | 계약 등록        |
| PATCH  | /api/contracts/:id/terminate   | 계약 해지        |
| GET    | /api/rent-payments             | 월세 납입 조회   |
| POST   | /api/rent-payments             | 월세 등록        |
| PATCH  | /api/rent-payments/:id/confirm | 납부 확인        |
| GET    | /api/maintenances              | 수리 내역 조회   |
| POST   | /api/maintenances              | 수리 등록        |
| GET    | /api/options                   | 옵션 목록 조회   |
| POST   | /api/options                   | 옵션 등록        |
| GET    | /api/technicians               | 수리기사 조회    |
| POST   | /api/technicians               | 수리기사 등록    |
| GET    | /api/real-estates              | 부동산 목록 조회 |
| POST   | /api/real-estates              | 부동산 등록      |
| GET    | /api/health                    | 헬스 체크        |

## 🏗 배포

### 프로덕션 빌드

```bash
# 클라이언트 빌드
npm run build

# 프로덕션 모드로 서버 실행
NODE_ENV=production npm run server
```

## � 데이터베이스 설계

### 테이블 목록

| No  | 테이블명         | 설명                 | 주요 컬럼                                                                                      |
| --- | ---------------- | -------------------- | ---------------------------------------------------------------------------------------------- |
| 1   | users            | 회원 (건물주)        | username, email, phone, password                                                               |
| 2   | buildings        | 건물                 | name, address, userId(FK)                                                                      |
| 3   | rooms            | 방 (호실)            | roomNumber, floor, area, status, buildingId(FK)                                                |
| 4   | options          | 옵션 (TV, 냉장고 등) | name, description, userId(FK)                                                                  |
| 5   | technicians      | 수리 기사            | name, phone, specialty, userId(FK)                                                             |
| 6   | real_estates     | 거래 부동산          | name, managerName, managerPhone, userId(FK)                                                    |
| 7   | contracts        | 계약                 | tenantName, deposit, monthlyRent, startDate, endDate, moveInDate, roomId(FK), realEstateId(FK) |
| 8   | contract_options | 계약-옵션 매핑       | contractId(FK), optionId(FK)                                                                   |
| 9   | rent_payments    | 월세 납입 내역       | billingMonth, amount, isPaid, contractId(FK)                                                   |
| 10  | maintenances     | 수리 내역            | location, description, cost, date, buildingId(FK), roomId(FK), technicianId(FK)                |

### ERD (Entity Relationship Diagram)

```mermaid
erDiagram
    users ||--o{ buildings : "owns"
    users ||--o{ options : "manages"
    users ||--o{ technicians : "manages"
    users ||--o{ real_estates : "manages"
    buildings ||--o{ rooms : "contains"
    buildings ||--o{ maintenances : "has"
    rooms ||--o{ contracts : "has"
    rooms ||--o{ maintenances : "has"
    real_estates ||--o{ contracts : "mediates"
    contracts }o--o{ options : "includes"
    contracts ||--o{ rent_payments : "generates"
    technicians ||--o{ maintenances : "performs"

    users {
        int id PK
        string username UK
        string email UK
        string phone
        string password
        string name
        datetime createdAt
        datetime updatedAt
    }

    buildings {
        int id PK
        string name
        string address
        text description
        int userId FK
        datetime createdAt
        datetime updatedAt
    }

    rooms {
        int id PK
        string roomNumber
        int floor
        float area
        enum status
        text description
        int buildingId FK
        datetime createdAt
        datetime updatedAt
    }

    options {
        int id PK
        string name
        string description
        int userId FK
        datetime createdAt
        datetime updatedAt
    }

    technicians {
        int id PK
        string name
        string phone
        string specialty
        text notes
        int userId FK
        datetime createdAt
        datetime updatedAt
    }

    real_estates {
        int id PK
        string name
        string managerName
        string managerPhone
        text notes
        int userId FK
        datetime createdAt
        datetime updatedAt
    }

    contracts {
        int id PK
        string contractNumber UK
        string tenantName
        string tenantPhone
        string tenantEmail
        decimal deposit
        decimal monthlyRent
        decimal managementFee
        int paymentDay
        date startDate
        date endDate
        date moveInDate
        enum status
        text notes
        int roomId FK
        int realEstateId FK
        datetime createdAt
        datetime updatedAt
    }

    contract_options {
        int id PK
        int contractId FK
        int optionId FK
        datetime createdAt
        datetime updatedAt
    }

    rent_payments {
        int id PK
        string billingMonth
        decimal amount
        date dueDate
        date paidDate
        boolean isPaid
        text notes
        int contractId FK
        datetime createdAt
        datetime updatedAt
    }

    maintenances {
        int id PK
        string location
        text description
        decimal cost
        date date
        text notes
        int buildingId FK
        int roomId FK
        int technicianId FK
        datetime createdAt
        datetime updatedAt
    }
```

### 상세 테이블 명세

#### 1. users (회원)

| 컬럼명    | 타입         | 제약조건           | 설명            |
| --------- | ------------ | ------------------ | --------------- |
| id        | INTEGER      | PK, AUTO_INCREMENT | 회원 ID         |
| username  | VARCHAR(50)  | NOT NULL, UNIQUE   | 아이디          |
| email     | VARCHAR(100) | NOT NULL, UNIQUE   | 이메일          |
| phone     | VARCHAR(20)  | NOT NULL           | 전화번호        |
| password  | VARCHAR(255) | NOT NULL           | 비밀번호 (해시) |
| name      | VARCHAR(100) |                    | 이름            |
| createdAt | DATETIME     | NOT NULL           | 생성일시        |
| updatedAt | DATETIME     | NOT NULL           | 수정일시        |

#### 2. buildings (건물)

| 컬럼명      | 타입         | 제약조건           | 설명      |
| ----------- | ------------ | ------------------ | --------- |
| id          | INTEGER      | PK, AUTO_INCREMENT | 건물 ID   |
| name        | VARCHAR(100) | NOT NULL           | 건물 이름 |
| address     | VARCHAR(255) | NOT NULL           | 건물 주소 |
| description | TEXT         |                    | 설명      |
| userId      | INTEGER      | FK → users.id      | 소유자 ID |
| createdAt   | DATETIME     | NOT NULL           | 생성일시  |
| updatedAt   | DATETIME     | NOT NULL           | 수정일시  |

#### 3. rooms (방/호실)

| 컬럼명      | 타입        | 제약조건           | 설명                                           |
| ----------- | ----------- | ------------------ | ---------------------------------------------- |
| id          | INTEGER     | PK, AUTO_INCREMENT | 방 ID                                          |
| roomNumber  | VARCHAR(20) | NOT NULL           | 방 호실 (예: 101호)                            |
| floor       | INTEGER     |                    | 층                                             |
| area        | FLOAT       |                    | 면적 (㎡)                                      |
| status      | ENUM        | DEFAULT 'vacant'   | 상태: vacant/occupied/maintenance/needs_repair |
| description | TEXT        |                    | 방 설명                                        |
| buildingId  | INTEGER     | FK → buildings.id  | 건물 ID                                        |
| createdAt   | DATETIME    | NOT NULL           | 생성일시                                       |
| updatedAt   | DATETIME    | NOT NULL           | 수정일시                                       |

**status 값:**

- `vacant`: 공실
- `occupied`: 입주중
- `maintenance`: 수리중
- `needs_repair`: 수리필요

#### 4. options (옵션)

| 컬럼명      | 타입         | 제약조건           | 설명                    |
| ----------- | ------------ | ------------------ | ----------------------- |
| id          | INTEGER      | PK, AUTO_INCREMENT | 옵션 ID                 |
| name        | VARCHAR(100) | NOT NULL           | 옵션명 (예: TV, 냉장고) |
| description | VARCHAR(255) |                    | 옵션 설명               |
| userId      | INTEGER      | FK → users.id      | 소유자 ID               |
| createdAt   | DATETIME     | NOT NULL           | 생성일시                |
| updatedAt   | DATETIME     | NOT NULL           | 수정일시                |

#### 5. technicians (수리기사)

| 컬럼명    | 타입         | 제약조건           | 설명                       |
| --------- | ------------ | ------------------ | -------------------------- |
| id        | INTEGER      | PK, AUTO_INCREMENT | 기사 ID                    |
| name      | VARCHAR(100) | NOT NULL           | 기사 이름                  |
| phone     | VARCHAR(20)  |                    | 연락처                     |
| specialty | VARCHAR(100) |                    | 전문 분야 (예: 전기, 배관) |
| notes     | TEXT         |                    | 메모                       |
| userId    | INTEGER      | FK → users.id      | 소유자 ID                  |
| createdAt | DATETIME     | NOT NULL           | 생성일시                   |
| updatedAt | DATETIME     | NOT NULL           | 수정일시                   |

#### 6. real_estates (거래 부동산)

| 컬럼명       | 타입         | 제약조건           | 설명          |
| ------------ | ------------ | ------------------ | ------------- |
| id           | INTEGER      | PK, AUTO_INCREMENT | 부동산 ID     |
| name         | VARCHAR(100) | NOT NULL           | 부동산 이름   |
| managerName  | VARCHAR(100) |                    | 담당자 이름   |
| managerPhone | VARCHAR(20)  |                    | 담당자 연락처 |
| notes        | TEXT         |                    | 메모          |
| userId       | INTEGER      | FK → users.id      | 소유자 ID     |
| createdAt    | DATETIME     | NOT NULL           | 생성일시      |
| updatedAt    | DATETIME     | NOT NULL           | 수정일시      |

#### 7. contracts (계약)

| 컬럼명         | 타입          | 제약조건             | 설명                            |
| -------------- | ------------- | -------------------- | ------------------------------- |
| id             | INTEGER       | PK, AUTO_INCREMENT   | 계약 ID                         |
| contractNumber | VARCHAR(50)   | UNIQUE               | 계약번호                        |
| tenantName     | VARCHAR(100)  | NOT NULL             | 임차인 이름                     |
| tenantPhone    | VARCHAR(20)   |                      | 임차인 연락처                   |
| tenantEmail    | VARCHAR(100)  |                      | 임차인 이메일                   |
| deposit        | DECIMAL(12,0) | NOT NULL             | 보증금                          |
| monthlyRent    | DECIMAL(12,0) | NOT NULL             | 월세                            |
| managementFee  | DECIMAL(12,0) | DEFAULT 0            | 관리비                          |
| paymentDay     | INTEGER       | DEFAULT 1            | 월세 납입일 (매월 N일)          |
| startDate      | DATE          | NOT NULL             | 계약 시작일                     |
| endDate        | DATE          | NOT NULL             | 계약 종료일                     |
| moveInDate     | DATE          |                      | 입주일                          |
| status         | ENUM          | DEFAULT 'active'     | 상태: active/expired/terminated |
| notes          | TEXT          |                      | 비고                            |
| roomId         | INTEGER       | FK → rooms.id        | 방 ID                           |
| realEstateId   | INTEGER       | FK → real_estates.id | 부동산 ID (선택)                |
| createdAt      | DATETIME      | NOT NULL             | 생성일시                        |
| updatedAt      | DATETIME      | NOT NULL             | 수정일시                        |

**status 값:**

- `active`: 활성
- `expired`: 만료
- `terminated`: 해지

#### 8. contract_options (계약-옵션 매핑)

| 컬럼명     | 타입     | 제약조건           | 설명     |
| ---------- | -------- | ------------------ | -------- |
| id         | INTEGER  | PK, AUTO_INCREMENT | 매핑 ID  |
| contractId | INTEGER  | FK → contracts.id  | 계약 ID  |
| optionId   | INTEGER  | FK → options.id    | 옵션 ID  |
| createdAt  | DATETIME | NOT NULL           | 생성일시 |
| updatedAt  | DATETIME | NOT NULL           | 수정일시 |

#### 9. rent_payments (월세 납입 내역)

| 컬럼명       | 타입          | 제약조건           | 설명              |
| ------------ | ------------- | ------------------ | ----------------- |
| id           | INTEGER       | PK, AUTO_INCREMENT | 납입 ID           |
| billingMonth | VARCHAR(7)    | NOT NULL           | 청구 월 (YYYY-MM) |
| amount       | DECIMAL(12,0) | NOT NULL           | 납부 금액         |
| dueDate      | DATE          | NOT NULL           | 납부 기한         |
| paidDate     | DATE          |                    | 실제 납부일       |
| isPaid       | BOOLEAN       | DEFAULT FALSE      | 납부 확인 여부    |
| notes        | TEXT          |                    | 비고              |
| contractId   | INTEGER       | FK → contracts.id  | 계약 ID           |
| createdAt    | DATETIME      | NOT NULL           | 생성일시          |
| updatedAt    | DATETIME      | NOT NULL           | 수정일시          |

#### 10. maintenances (수리내역)

| 컬럼명       | 타입          | 제약조건            | 설명                    |
| ------------ | ------------- | ------------------- | ----------------------- |
| id           | INTEGER       | PK, AUTO_INCREMENT  | 수리 ID                 |
| location     | VARCHAR(100)  | NOT NULL            | 장소 (방 호실, 옥상 등) |
| description  | TEXT          | NOT NULL            | 수리 내용               |
| cost         | DECIMAL(12,0) | DEFAULT 0           | 수리 금액               |
| date         | DATE          | NOT NULL            | 수리 날짜               |
| notes        | TEXT          |                     | 비고                    |
| buildingId   | INTEGER       | FK → buildings.id   | 건물 ID                 |
| roomId       | INTEGER       | FK → rooms.id       | 방 ID (선택)            |
| technicianId | INTEGER       | FK → technicians.id | 수리기사 ID (선택)      |
| createdAt    | DATETIME      | NOT NULL            | 생성일시                |
| updatedAt    | DATETIME      | NOT NULL            | 수정일시                |

### 테이블 생성 스크립트

테이블 생성 SQL 스크립트는 `server/scripts/` 폴더에서 확인할 수 있습니다:

- `create-tables-sqlite.sql` - SQLite용
- `create-tables-mysql.sql` - MySQL용
- `create-tables-postgres.sql` - PostgreSQL용

## �📝 라이선스

ISC
