## Index
- query
  - Log in (email, password)
- mutation
  - Sign up(회원, 트레이너)


## 회원
### 홈
- query
  - member info - inbody(m_id)

### 수업
- query
  - session(m_id) - exercise(session_id) - volume(exercise_id)

### 채팅
- query ??
- mutation ??

### 전체
- query
  - member info - inbody(m_id)
- mutation
  - 비밀번호 변경(m_id, password, newPassword)
  - 정보 수정(m_id, email, phone)
  - 탈퇴(m_id, password)
  - 인바디 추가(inbody_date, weight, skeletal_muscle, body_fat) 
