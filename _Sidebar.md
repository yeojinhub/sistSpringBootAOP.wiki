# AOP 기능 설명
```
## 🎯 주요 Aspect
- `@Around` 어노테이션을 통해 메서드 실행 전/후 로깅
- 실행 시간 측정

## 🔧 포인트컷 대상
@Pointcut("execution(* com.example..controller..*(..))")
```