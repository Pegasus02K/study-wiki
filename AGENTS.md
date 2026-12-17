# 저장소 탐색 지침

이 저장소는 학습 노트와 참고 자료를 모아 둔 Study Wiki입니다. 경로는 저장소 루트를 기준으로 합니다. 전체 자료 목록과 주제별 대표 파일은 [README.md](README.md)에서 확인하세요.

## 요청에 맞는 경로 찾기

사용자가 파일이나 디렉터리를 지정하면 해당 경로부터 확인하세요. 주제만 지정했다면 아래 표에서 시작 경로를 고르고, 해당 디렉터리의 파일명과 TXT 내용을 검색하세요. PDF 자료가 필요한 경우 README의 장별 색인이나 파일명을 참고해 해당 PDF를 확인하세요.

| 요청 주제 | 먼저 볼 경로 | 주요 자료 |
| --- | --- | --- |
| 자료구조, 알고리즘, 코딩 테스트 | [study/algorithmstudy/](study/algorithmstudy/) | 장별 PDF, 문제 풀이, C++ 자료구조 구현과 LeetCode 노트 |
| C++ 언어와 표준 라이브러리 | [study/cppstudy/](study/cppstudy/) | C++ 학습 노트, 디자인 패턴, 참고 PDF, 교재 예제 설명과 입력 데이터 |
| C, UNIX 시스템 프로그래밍 | [study/cstudy/](study/cstudy/) | C 학습 노트 `cstudy.txt`, UNIX 시스템 프로그래밍 노트 `apue.txt` |
| SQL, Redis | [study/db/](study/db/) | SQL 노트와 SQL Cookbook, Redis 기본 노트와 RDB·AOF 보충 노트 |
| JavaScript, React | [study/javascript/](study/javascript/) | React 노트 `react.txt` |
| Java, JVM, Java 웹, Spring, JPA, Kafka | [study/javastudy/](study/javastudy/) | Java 버전과 성능, REST와 WebSocket, Spring Security·Batch·MSA, JPA와 Kafka 노트 |
| 설계, 아키텍처, 분산 시스템, 인프라 | [study/others/](study/others/) | 클린 코드, 클린 아키텍처, 디자인 패턴, MSA, gRPC, Kubernetes, Istio, Elastic Stack, NoSQL |
| Python | [study/python/](study/python/) | 입문과 심화 노트 `python1.txt`~`python4.txt` |
| Rust | [study/rust/](study/rust/) | Rust 공식 가이드 학습 노트 `rust.txt` |

## 주제가 겹치거나 예제 자료를 찾는 경우

- C++로 푼 코딩 테스트나 자료구조 구현은 [study/algorithmstudy/](study/algorithmstudy/)부터 확인하세요. STL 컨테이너나 표준 알고리즘 자체가 주제라면 [study/cppstudy/](study/cppstudy/)부터 확인하세요.
- *Professional C++*의 장별 예제 설명과 입력 데이터는 [study/cppstudy/professionalcpp/](study/cppstudy/professionalcpp/)의 `cNN_code/`에서 찾으세요. 스마트 포인터는 `c07_code/`, 컨테이너는 `c17_code/`, 표준 알고리즘은 `c18_code/`, 동시성은 `c23_code/`를 확인하세요. 별도의 예제 입력 데이터는 [study/cppstudy/source/](study/cppstudy/source/)의 `ch07/`과 `ch16/`에 있습니다.
- Redis는 [study/db/](study/db/)의 `redis.txt`와 `tempo.txt`부터 확인하고, 추가 내용은 [study/others/](study/others/)의 `redis.txt`와 `redis2.txt`에서 찾으세요.
- Spring 기반 MSA는 [study/javastudy/](study/javastudy/)의 `springmsa*.txt`부터, 일반 MSA와 인프라 주제는 [study/others/](study/others/)부터 확인하세요. 디자인 패턴도 C++ 구현이 주제라면 `study/cppstudy/cppdesignpattern.txt`, 일반 설계가 주제라면 `study/others/designpattern.txt`부터 확인하세요.
