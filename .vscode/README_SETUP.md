# VSCode에서 서버 실행 가이드

## 1. 사전 요구사항

### 필수 VSCode 확장 프로그램 설치
1. **Extension Pack for Java** (Microsoft)
2. **Spring Boot Extension Pack** (Pivotal)

VSCode에서 `Cmd+Shift+X`를 눌러 Extensions를 열고 검색해서 설치하세요.

### Maven 설치 (권장)
```bash
brew install maven
```

## 2. 서버 실행 방법

### 방법 1: VSCode 디버거로 실행 (가장 간단)
1. `F5` 키를 누르거나
2. 좌측 메뉴에서 "Run and Debug" (또는 `Cmd+Shift+D`) 선택
3. 상단에서 **"Spring Boot-SpApplication"** 선택
4. 재생 버튼 클릭 또는 `F5`

### 방법 2: Maven 명령어로 실행
```bash
mvn spring-boot:run
```

### 방법 3: Java 소스 파일에서 직접 실행
1. `src/main/java/mip/mva/sp/SpApplication.java` 파일 열기
2. `main` 메서드 위에 표시되는 "Run" 버튼 클릭

## 3. 서버 접속 정보
- 포트: **8280**
- URL: http://localhost:8280

## 4. 문제 해결

### Maven이 없는 경우
Homebrew로 Maven 설치:
```bash
brew install maven
```

### 의존성 오류가 발생하는 경우
```bash
mvn clean install -DskipTests
```

### VSCode가 프로젝트를 인식하지 못하는 경우
1. `Cmd+Shift+P` 실행
2. "Java: Clean Java Language Server Workspace" 선택
3. VSCode 재시작

## 5. 로그 확인
- 로그 파일 위치: `./logs/app.log`
- 콘솔에서 실시간 로그 확인 가능
