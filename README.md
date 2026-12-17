# Study Wiki

프로그래밍 언어, 알고리즘, 데이터베이스, 소프트웨어 설계와 인프라를 공부할 때 참고하는 자료 모음입니다. [study/](study/)에 PDF 11개와 TXT 157개가 주제별로 정리되어 있습니다.

## 디렉터리 구조

| 경로 | 파일 수 | 내용 |
| --- | ---: | --- |
| [algorithmstudy/](study/algorithmstudy/) | 18 | 자료구조, 알고리즘, 코딩 테스트 |
| [cppstudy/](study/cppstudy/) | 98 | C++ 학습 노트, 참고 PDF, 예제 설명과 입력 데이터 |
| [cstudy/](study/cstudy/) | 2 | C와 UNIX 시스템 프로그래밍 |
| [db/](study/db/) | 4 | SQL과 Redis |
| [javascript/](study/javascript/) | 1 | React |
| [javastudy/](study/javastudy/) | 27 | Java, JVM, 웹, Spring, JPA, Kafka |
| [others/](study/others/) | 13 | 설계, 아키텍처, 분산 시스템, 인프라 |
| [python/](study/python/) | 4 | 파이썬 입문과 심화 |
| [rust/](study/rust/) | 1 | Rust 공식 가이드 학습 노트 |

## 알고리즘과 자료구조

| 장 | PDF |
| --- | --- |
| 01 | [시간 복잡도](study/algorithmstudy/chap01_time_complexity.pdf) |
| 02 | [재귀](study/algorithmstudy/chap02_recursion.pdf) |
| 03 | [정렬](study/algorithmstudy/chap03_sorting.pdf) |
| 04 | [탐색 트리](study/algorithmstudy/chap04_search_tree.pdf) |
| 05 | [해싱](study/algorithmstudy/chap05_hashing.pdf) |
| 06 | [그래프](study/algorithmstudy/chap06_graph.pdf) |
| 07 | [동적 계획법](study/algorithmstudy/chap07_dynamic_prog.pdf) |
| 08 | [사례 연구](study/algorithmstudy/chap08_case_study.pdf) |

- C++ 자료구조 노트와 LeetCode 정리 [algorithm_in_cpp.txt](study/algorithmstudy/algorithm_in_cpp.txt), [cppleetcodestudy.txt](study/algorithmstudy/cppleetcodestudy.txt)
- 문제 풀이 노트는 `algorithmstudy1_1.txt`와 `algorithmstudy1_2.txt`에서 시작해 `algorithmstudy2.txt`부터 `algorithmstudy4.txt`까지 이어집니다. [첫 노트](study/algorithmstudy/algorithmstudy1_1.txt)
- 추가 알고리즘 노트 [misc_algo.txt](study/algorithmstudy/misc_algo.txt), [misc_algo2.txt](study/algorithmstudy/misc_algo2.txt), [misc_algo3.txt](study/algorithmstudy/misc_algo3.txt)

## C와 C++

- C 학습 노트와 UNIX 시스템 프로그래밍 정리 [cstudy.txt](study/cstudy/cstudy.txt), [apue.txt](study/cstudy/apue.txt)
- C++ 기본 노트는 `cppstudy.txt`부터 `cppstudy10.txt`까지 있으며 디자인 패턴 노트가 별도로 있습니다. [첫 노트](study/cppstudy/cppstudy.txt), [디자인 패턴](study/cppstudy/cppdesignpattern.txt)
- C++ 참고 PDF [main.pdf](study/cppstudy/main.pdf), [Scott Meyers의 Overview of the New CPP](study/cppstudy/Scott%20Meyers%20-%20Overview%20of%20the%20New%20CPP%20Apr%202011.pdf)

| C++ 하위 경로 | 내용 |
| --- | --- |
| [professionalcpp/](study/cppstudy/professionalcpp/) | `cNN_code/` 장별 예제 설명과 입력 데이터 82개. [스마트 포인터](study/cppstudy/professionalcpp/c07_code/), [컨테이너](study/cppstudy/professionalcpp/c17_code/), [표준 알고리즘](study/cppstudy/professionalcpp/c18_code/), [동시성](study/cppstudy/professionalcpp/c23_code/) |
| [source/ch07/](study/cppstudy/source/ch07/) | 예제 입력 데이터 `carinfo.txt`, `contrib.txt` |
| [source/ch16/](study/cppstudy/source/ch16/) | 예제 입력 데이터 `tobuy.txt` |

## Java와 Spring

| 주제 | 파일 |
| --- | --- |
| Java 기본과 버전 변화 | `javastudy1.txt`부터 `javastudy6.txt`까지, [Java 8에서 11로](study/javastudy/java-8-to-11.txt) |
| JVM과 성능 | [JVM](study/javastudy/jvm.txt), [Java 성능](study/javastudy/javaperformance2.txt) |
| 웹 | `javawebstudy1*.txt` 3개, [REST](study/javastudy/rest.txt), [WebSocket](study/javastudy/websocket.txt) |
| Spring | `springstudy*.txt` 3개, [Spring Security](study/javastudy/spring-security.txt), `springbatchstudy*.txt` 2개, `springmsa*.txt` 2개 |
| 데이터와 메시징 | [JPA](study/javastudy/jpastudy.txt), [Spring Boot JPA](study/javastudy/springbootjpa.txt), [Kafka](study/javastudy/kafka.txt), [Kafka 후속 노트](study/javastudy/kafka2.txt) |

`jvm - 복사본.txt`은 원래 파일명으로 보관되어 있습니다. [Java 전체 파일](study/javastudy/)

## 웹과 기타 프로그래밍 언어

- JavaScript [React 노트](study/javascript/react.txt)
- Python [모던 파이썬 입문](study/python/python1.txt), [Expert Python Programming](study/python/python2.txt), [Effective Python](study/python/python3.txt), [Fluent Python](study/python/python4.txt)
- Rust [러스트 프로그래밍 공식 가이드 노트](study/rust/rust.txt)

## 데이터베이스, 설계, 인프라

- SQL [학습 노트](study/db/sql.txt), [SQL Cookbook 2판 PDF](study/db/O-Reilly-SQL-Cookbook-2nd-Edition-Final.pdf)
- Redis [기본 노트](study/db/redis.txt), [RDB·AOF 보충 노트](study/db/tempo.txt), [추가 노트](study/others/redis.txt), [후속 노트](study/others/redis2.txt)
- 설계 [클린 코드](study/others/cleancode.txt), [클린 아키텍처](study/others/cleanarchitecture.txt), [디자인 패턴](study/others/designpattern.txt)
- 분산 시스템과 인프라 [MSA](study/others/msa.txt), [gRPC](study/others/grpc.txt), [Kubernetes](study/others/kubernetes.txt), [Istio](study/others/istio.txt), [Elastic Stack](study/others/elasticstack.txt), [NoSQL](study/others/nosql.txt)
- 보충 노트 [전공 지식](study/others/misc.txt), [Java 관련 메모](study/others/misc_java.txt)
