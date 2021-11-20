## Index
- `query`
  - Log in (email, password)

- `mutation`
  - Sign up (회원, 트레이너)


## 회원
### 1. 홈
- `query`
  - member info - inbody(m_id)

### 2. 수업
- `query`
  - session(m_id) - exercise(session_id) - volume(exercise_id)

### 3. 채팅
- `query`
  - 공지, 메시지, 사진

- `mutation`
  - 실시간 대화(socket io), 사진 삭제 

### 4. 전체
- `query`
  - member info - inbody(m_id)

- `mutation`
  - 비밀번호 변경(m_id, password, newPassword)
  - 정보 수정(m_id, email, phone)
  - 탈퇴(m_id, password)
  - 인바디 추가(inbody_date, weight, skeletal_muscle, body_fat) 


## 트레이너
### 수업
- query
  - 

### 회원
- query
  - 

### 운동
- query
  - 
- mutation
  - 

### 전체
- query
  - 
- mutation
  - 비밀번호 변경(m_id, password, newPassword)
  - 정보 수정(m_id, email, phone)
  - 탈퇴(m_id, password)
  - 
