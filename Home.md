Welcome to the sistSpringBootAOP wiki!

# sistSpringBootAOP
```
Spring AOP를 활용하여 공통 기능(로깅, 예외 처리 등)을 모듈화한 학습용 프로젝트입니다.

## 🎯 목표
- 비즈니스 로직과 공통 기능의 분리
- AOP 기반 로깅 및 예외처리 구현 학습

## 🛠 기술 스택
- Java 17
- Spring Boot
- Spring AOP
- Lombok
- JUnit 5
- Gradle

## 📁 주요 기능
- 요청/응답 로그 자동 추적
- 실행 시간 측정
- 예외 처리 공통화
```

# Getting Started
```
## 📌 개발 환경
- Java 17
- Gradle 8.x
- IDE: Eclipse

## ✅ 실행 방법
./gradlew bootRun
```

# 📦 프로젝트 구조 설명
```
# 프로젝트 구조 설명
com.example.aop
├── aop # Aspect 클래스들
├── controller # REST API 컨트롤러
├── dto # 데이터 전송 객체
├── exception # 공통 예외 처리
├── service # 비즈니스 로직
└── util # 공통 유틸
```

# AOP 기능 설명
```
## 🎯 주요 Aspect
- `@Around` 어노테이션을 통해 메서드 실행 전/후 로깅
- 실행 시간 측정

## 🔧 포인트컷 대상
@Pointcut("execution(* com.example..controller..*(..))")
```
