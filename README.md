# 서울경제 AI NOVA
빅카인즈 AI 기반 심리스 뉴스 서비스
키워드 중심 뉴스 클러스터링 및 종합 요약 시스템

## 목차
[1. 서버 적용](#1-서버-적용)
[2. 클라이언트 적용](#2-클라이언트-적용)

## 1. 서버 적용 
**반드시 AWS를 사용할 필요는 없고 자체적으로 구축해도 무방합니다만, 여기서는 AWS 기준으로 설명합니다.**
<img width="1249" height="857" alt="Image" src="https://github.com/user-attachments/assets/39128153-f542-403f-9ac6-cc690b0df9bc" />
- Lambda
- S3
- Step Functions
- CloudFront
- EventBridge

### 1) Lambda 함수 생성
코드는 모두 올리되, batchAPI의 핸들러 별/handlerAPI는 람다 함수를 각각 다르게 생성하고 handler 설정 변경합니다.  
batchAPI는 Step Functions에서 각 람다 함수를 호출하는 구조로 설계합니다. 설계 방식에 따라 람다 함수 설정 및 개수도 변경 가능하니 원하는대로 설계합니다.  
현재는 키워드 추출, 이슈맵 생성, 요약 생성 람다 함수로 구성되어 있습니다.  
handlerAPI는 클라이언트에서 호출하는 람다 함수로, 람다 URL을 클라이언트에 적용합니다. CORS 설정도 적용해야 합니다.  
또한 람다별 IAM 권한도 추가해야 합니다. S3 저장, bedrock 사용 시 알맞는 권한을 추가해줍니다.  

### 2) S3 버킷 생성
- Lambda 코드 업로드용 버킷  
- 데이터 저장용 버킷(이슈맵, 요약내용, 키워드)  

### 3) Step Functions + EventBridge 생성
Lambda 함수들을 호출하는 Step Functions 생성합니다.  
하루에 2번 실행되도록 EventBridge도 설정합니다.  

### 4) CloudFront 생성
S3 버킷과 연동하여 비용 절감을 위해 사용합니다.  


## 2. 클라이언트 적용
## 사전 준비
- FVM 기반 Flutter 3.35.4 (`.fvmrc` 참고)
- 해당 Flutter 번들에 포함된 Dart SDK
- S3 버킷과 CloudFront에 배포할 수 있는 자격이 설정된 AWS CLI

## 로컬 환경 구성
1) FVM으로 Flutter 설치: `fvm install`
2) 의존성 설치: `fvm flutter pub get`
3) 로컬 웹 실행 예시: `fvm flutter run -d chrome`

## 웹 빌드
1) 프로덕션 빌드 생성:
   `fvm flutter build web`
2) 결과물은 `build/web`에 생성됩니다.

## AWS S3 + CloudFront 배포
웹 빌드 결과(`build/web`)를 S3 버킷에 업로드하고 CloudFront로 서빙합니다.

1) 웹 번들 빌드 완료 후 진행합니다.
2) S3 동기화(버킷명: `sedaily-ai-nova`):
3) 업로드 후 CloudFront 캐시 무효화:
4) CloudFront 도메인(또는 커스텀 도메인)에서 최신 빌드를 확인합니다.

