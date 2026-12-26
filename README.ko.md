# DDS C++ 클라이언트

**한국어** · [English](README.md)

> 독립적으로 생성되는 메시지 모듈, 정적/공유 라이브러리, CMake 소비자 타깃을 갖춘 C++20 RTI Connext DDS 코어입니다.

![C++](https://img.shields.io/badge/C%2B%2B-20-00599C)
![CMake](https://img.shields.io/badge/build-CMake-064F8C)
![RTI Connext DDS](https://img.shields.io/badge/RTI%20Connext%20DDS-7.3.1-0F6CBD)

이 저장소는 [DDSClient](https://github.com/saturnone1/DDSClient)의 `DDSCPP/` 하위 모듈입니다. 공통 XML 정의·코드 생성기·CLI 소스·빌드 도구는 상위 저장소가 관리하므로 **상위 저장소 checkout에서 빌드**하십시오. 단독 clone에는 포함되어 있지 않습니다.

## 주요 기능

- 공개 진입점 `<dds_cpp/DdsCpp.hpp>`, 정적·공유 라이브러리 타깃.
- 새 메시지 스키마는 코어와 분리된 별도 모듈로 생성됩니다.
- 연결 옵션으로 모듈·토픽·Domain·QoS를 선택하며 독립 연결은 각자의 런타임 자원을 소유합니다.
- 응답 없는 콜백이 종료를 무기한 막지 않도록 시간 제한이 있는 정리 상태를 노출합니다.
- 인메모리 전송(테스트 전용), 스모크·RTI 전달·소비자 테스트.

## 구조

```mermaid
flowchart LR
  xml[상위 definitions/*.xml] --> gen[generated/ 메시지 모듈]
  inc[core/include/dds_cpp<br/>공개 API] --> src[core/src<br/>수명 · 설정 · RTI 전송]
  gen --> src
  src --> rti[(RTI Connext DDS 7.3.1)]
  cmake[cmake/<br/>모듈 통합 + 패키지 설정] --> consumer[find_package DDSClient]
```

## 빌드·설치·사용

Windows에서 PowerShell 7, CMake, Python, Visual Studio x64 C++ 도구, RTI Connext가 필요합니다.

```powershell
git clone --recurse-submodules https://github.com/saturnone1/DDSClient.git
cd DDSClient
./build.ps1 -Language Cpp -Target Windows -WithTests -WithCli
cmake --install DDSCPP/build --config Release --prefix DDSCPP/artifacts/install
```

설치된 소비자는 `find_package(DDSClient CONFIG REQUIRED)`를 사용합니다. 타깃과 API는 상위 [C++ 가이드](https://github.com/saturnone1/DDSClient/blob/main/docs/cpp.md), [설정 가이드](https://github.com/saturnone1/DDSClient/blob/main/docs/configuration.md), [구조 가이드](https://github.com/saturnone1/DDSClient/blob/main/docs/architecture.md)에 있습니다. Rocky Linux·폐쇄망 패키징은 상위 [빌드 가이드](https://github.com/saturnone1/DDSClient/blob/main/docs/build.md)를 참고하십시오.

## 요구 환경

C++20 컴파일러, CMake, Python, PowerShell 7, RTI Connext DDS 7.3.1(설치 파일·네이티브 라이브러리·런타임 라이선스는 별도 준비).

## 라이선스

저장소에 라이선스 파일이 없어 기본적으로 모든 권리가 소유자에게 있습니다. RTI Connext DDS는 RTI 라이선스를 따르는 서드파티 소프트웨어입니다.
