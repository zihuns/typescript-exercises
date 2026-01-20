# 문제은행 10강 - 유틸리티 타입
## 문제 1. 회원가입 폼 데이터의 일부만 채워진 상태를 처리하기 위해, 모든 속성이 선택적인 타입을 생성하는 문제입니다.
```javascript
function updateUserForm(
  user: User,
  updates: Partial<User>
): User {
  return { ...user, ...updates };
}
```
## 문제 2. 프로필 페이지에 표시할 사용자 정보에서 필요한 속성만 선택하는 문제입니다.
```javascript
function getProfileSummary(
  user: UserProfile
): Pick<UserProfile, "id" | "name"> {
  return { id: user.id, name: user.name };
}
```
## 문제 3. 데이터베이스 저장 시 민감한 정보를 제외하는 문제입니다.
```javascript
function filterSensitiveInfo(
  user: User
): Omit<User, "password"> {
    const {password, ...rest} = user;
  return rest;
}
```
## 문제 4. 팀 관리 시스템을 설계하세요. 각 팀은 여러 멤버로 구성되며, 관리자는 특정 역할에 따라 데이터를 조작할 수 있습니다.
```javascript
// 1. `createTeamMember` 함수
function createTeamMember(data:  Partial<TeamMember> & Pick<TeamMember, "id">): TeamMember {
  return {
    id: data.id,
    name: data.name || "",
    email: data.email || "",
    role: data.role || "developer",
    isActive: data.isActive ?? true,
  };
}

// 2. `filterTeamMembers` 함수
function filterTeamMembers(
  members: TeamMember[],
  filter: Pick<TeamMember, "role" | "isActive">
): TeamMember[] {
  return members.filter(
    (member) =>
      member.role === filter.role && member.isActive === filter.isActive
  );
}

// 3. `removeSensitiveInfo` 함수
function removeSensitiveInfo(members: TeamMember[]): Omit<TeamMember, "email">[] {
  return members.map(({ email, ...rest }) => rest);
}
```