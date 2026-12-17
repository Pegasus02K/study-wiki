# misc_algo3 알고리즘 문제 50선

## 목차

| 순위 | 문제 | 난이도 | 유형 |
| ---: | --- | --- | --- |
| 01 | [Two Sum · 1](#01-two-sum-leetcode-1) | 하 (Easy) | 배열 · 해시맵 |
| 02 | [Valid Parentheses · 20](#02-valid-parentheses-leetcode-20) | 하 (Easy) | 문자열 · 스택 |
| 03 | [Best Time to Buy and Sell Stock · 121](#03-best-time-to-buy-and-sell-stock-leetcode-121) | 하 (Easy) | 배열 · 두 포인터 |
| 04 | [Reverse Linked List · 206](#04-reverse-linked-list-leetcode-206) | 하 (Easy) | 연결 리스트 · 포인터 |
| 05 | [Merge Two Sorted Lists · 21](#05-merge-two-sorted-lists-leetcode-21) | 하 (Easy) | 연결 리스트 · 두 포인터 |
| 06 | [Contains Duplicate · 217](#06-contains-duplicate-leetcode-217) | 하 (Easy) | 배열 · 해시 집합 |
| 07 | [Valid Anagram · 242](#07-valid-anagram-leetcode-242) | 하 (Easy) | 문자열 · 빈도표 |
| 08 | [Longest Substring Without Repeating Characters · 3](#08-longest-substring-without-repeating-characters-leetcode-3) | 중 (Medium) | 문자열 · 슬라이딩 윈도우 |
| 09 | [3Sum · 15](#09-3sum-leetcode-15) | 중 (Medium) | 정렬 · 두 포인터 |
| 10 | [Group Anagrams · 49](#10-group-anagrams-leetcode-49) | 중 (Medium) | 문자열 · 해시맵 |
| 11 | [Longest Consecutive Sequence · 128](#11-longest-consecutive-sequence-leetcode-128) | 중 (Medium) | 배열 · 해시 집합 |
| 12 | [Product of Array Except Self · 238](#12-product-of-array-except-self-leetcode-238) | 중 (Medium) | 배열 · 누적 곱 |
| 13 | [Maximum Subarray · 53](#13-maximum-subarray-leetcode-53) | 중 (Medium) | 배열 · 동적 계획법 |
| 14 | [Merge Intervals · 56](#14-merge-intervals-leetcode-56) | 중 (Medium) | 정렬 · 구간 |
| 15 | [Search a 2D Matrix · 74](#15-search-a-2d-matrix-leetcode-74) | 중 (Medium) | 이진 탐색 · 행렬 |
| 16 | [Search in Rotated Sorted Array · 33](#16-search-in-rotated-sorted-array-leetcode-33) | 중 (Medium) | 이진 탐색 · 회전 배열 |
| 17 | [Find First and Last Position of Element in Sorted Array · 34](#17-find-first-and-last-position-of-element-in-sorted-array-leetcode-34) | 중 (Medium) | 이진 탐색 · 경계 탐색 |
| 18 | [Number of Islands · 200](#18-number-of-islands-leetcode-200) | 중 (Medium) | 그래프 · 격자 · BFS |
| 19 | [Course Schedule · 207](#19-course-schedule-leetcode-207) | 중 (Medium) | 유향 그래프 · DFS · 사이클 |
| 20 | [Binary Tree Level Order Traversal · 102](#20-binary-tree-level-order-traversal-leetcode-102) | 중 (Medium) | 이진 트리 · BFS |
| 21 | [Maximum Depth of Binary Tree · 104](#21-maximum-depth-of-binary-tree-leetcode-104) | 하 (Easy) | 이진 트리 · DFS · BFS |
| 22 | [Validate Binary Search Tree · 98](#22-validate-binary-search-tree-leetcode-98) | 중 (Medium) | 이진 탐색 트리 · DFS |
| 23 | [Invert Binary Tree · 226](#23-invert-binary-tree-leetcode-226) | 하 (Easy) | 이진 트리 · DFS |
| 24 | [Linked List Cycle · 141](#24-linked-list-cycle-leetcode-141) | 하 (Easy) | 연결 리스트 · 두 포인터 |
| 25 | [Remove Nth Node From End of List · 19](#25-remove-nth-node-from-end-of-list-leetcode-19) | 중 (Medium) | 연결 리스트 · 두 포인터 |
| 26 | [Min Stack · 155](#26-min-stack-leetcode-155) | 중 (Medium) | 자료구조 설계 · 스택 |
| 27 | [Daily Temperatures · 739](#27-daily-temperatures-leetcode-739) | 중 (Medium) | 배열 · 단조 스택 |
| 28 | [Container With Most Water · 11](#28-container-with-most-water-leetcode-11) | 중 (Medium) | 배열 · 두 포인터 |
| 29 | [Subarray Sum Equals K · 560](#29-subarray-sum-equals-k-leetcode-560) | 중 (Medium) | 배열 · 누적 합 · 해시맵 |
| 30 | [Coin Change · 322](#30-coin-change-leetcode-322) | 중 (Medium) | 동적 계획법 · 무한 배낭 |
| 31 | [Climbing Stairs · 70](#31-climbing-stairs-leetcode-70) | 하 (Easy) | 동적 계획법 · 점화식 |
| 32 | [Unique Paths · 62](#32-unique-paths-leetcode-62) | 중 (Medium) | 격자 · 동적 계획법 |
| 33 | [Longest Increasing Subsequence · 300](#33-longest-increasing-subsequence-leetcode-300) | 중 (Medium) | 배열 · 동적 계획법 |
| 34 | [Subsets · 78](#34-subsets-leetcode-78) | 중 (Medium) | 배열 · 백트래킹 |
| 35 | [Permutations · 46](#35-permutations-leetcode-46) | 중 (Medium) | 배열 · 백트래킹 |
| 36 | [Combination Sum · 39](#36-combination-sum-leetcode-39) | 중 (Medium) | 백트래킹 · 조합 |
| 37 | [Generate Parentheses · 22](#37-generate-parentheses-leetcode-22) | 중 (Medium) | 문자열 · 백트래킹 |
| 38 | [Clone Graph · 133](#38-clone-graph-leetcode-133) | 중 (Medium) | 그래프 · DFS · 해시맵 |
| 39 | [Rotting Oranges · 994](#39-rotting-oranges-leetcode-994) | 중 (Medium) | 그래프 · 격자 · 다중 시작점 BFS |
| 40 | [Lowest Common Ancestor of a Binary Search Tree · 235](#40-lowest-common-ancestor-of-a-binary-search-tree-leetcode-235) | 하 (Easy) | 이진 탐색 트리 · 탐색 |
| 41 | [Kth Smallest Element in a BST · 230](#41-kth-smallest-element-in-a-bst-leetcode-230) | 중 (Medium) | 이진 탐색 트리 · 중위 순회 · 스택 |
| 42 | [Insert Interval · 57](#42-insert-interval-leetcode-57) | 중 (Medium) | 배열 · 구간 |
| 43 | [Sliding Window Maximum · 239](#43-sliding-window-maximum-leetcode-239) | 상 (Hard) | 배열 · 슬라이딩 윈도우 · 단조 덱 |
| 44 | [Largest Rectangle in Histogram · 84](#44-largest-rectangle-in-histogram-leetcode-84) | 상 (Hard) | 배열 · 단조 스택 |
| 45 | [Trapping Rain Water · 42](#45-trapping-rain-water-leetcode-42) | 상 (Hard) | 배열 · 두 포인터 |
| 46 | [Minimum Window Substring · 76](#46-minimum-window-substring-leetcode-76) | 상 (Hard) | 문자열 · 슬라이딩 윈도우 · 해시맵 |
| 47 | [LRU Cache · 146](#47-lru-cache-leetcode-146) | 중 (Medium) | 자료구조 설계 · 해시맵 · 이중 연결 리스트 |
| 48 | [Network Delay Time · 743](#48-network-delay-time-leetcode-743) | 중 (Medium) | 가중 유향 그래프 · 다익스트라 · 최소 힙 |
| 49 | [Edit Distance · 72](#49-edit-distance-leetcode-72) | 중 (Medium) | 문자열 · 2차원 동적 계획법 |
| 50 | [Counting Bits · 338](#50-counting-bits-leetcode-338) | 하 (Easy) | 비트 · 동적 계획법 |

### 선정 기준과 읽는 법

원문에 Python 풀이가 있는 문제 가운데 50개를 골랐다. 정렬과 탐색, 그래프 순회, 동적 계획법 등 반복해서 쓰이는 풀이 패턴의 대표성과 다른 문제에 적용할 수 있는 범위를 우선했다. 앞쪽에는 기본기와 핵심 패턴을 두고, 뒤쪽에는 제약이 까다롭거나 여러 자료구조를 결합하는 응용을 배치했다. 난이도는 위키의 표기를 우선 적용했다.

문제 설명은 한국어로 정리했고 예시는 위키에서 가져왔다. 각 Python 코드에는 원문 줄 번호를 붙였다. 제출용 이름·임포트와 주석을 보완했고, 동작을 바꾼 수정은 문제별로 기록했다. C++17·Java 17 섹션은 각 문제에 실은 Python 풀이 중 옮긴 버전을 명시한다. 연결 리스트·트리·그래프 문제의 Python 코드에는 로컬 연습용 노드 정의가 들어 있다. 복잡도에서 추가 공간은 별도 표시가 없으면 반환 결과를 제외한다.

[Study Wiki · misc_algo3.txt](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt)

## 01. Two Sum (LeetCode 1)

**난이도** 하 (Easy) · **유형** 배열 · 해시맵

### 문제

정수 배열 nums에서 합이 target인 서로 다른 두 원소의 인덱스를 반환한다. 인덱스의 순서는 자유다.

**제약 조건** 원소가 두 개 이상이며 정답 쌍은 정확히 하나다. 2 ≤ nums.length ≤ 10⁴, −10⁹ ≤ nums[i], target ≤ 10⁹.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L623-L715) · [LeetCode 문제](https://leetcode.com/problems/two-sum/)

### 예시

**예시 1**

```text
입력
nums = [2,7,11,15], target = 9

반환값
[0,1]
```

**예시 2**

```text
입력
nums = [3,2,4], target = 6

반환값
[1,2]
```

**예시 3**

```text
입력
nums = [3,3], target = 6

반환값
[0,1]
```

두 인덱스의 순서는 바뀔 수 있다.

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 값 n에 필요한 보수 target − n을 이미 본 값에서 찾는다. 조회를 먼저 해 같은 원소를 두 번 사용하지 않는다.

#### 풀이 1. 해시맵으로 보수 찾기

시간 **평균 O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L673-L682)

```python
from typing import List


class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        # 현재 값 n에 필요한 보수 target − n을 이미 본 값에서 찾는다. 조회를 먼저 해 같은 원소를 두 번 사용하지 않는다.
        prevMap = {} # val -> index

        for i, n in enumerate(nums):
            diff = target - n
            if diff in prevMap:
                return [prevMap[diff], i]
            prevMap[n] = i
        return # 답은 항상 있으니 뭔가 할 일은 없다
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 해시맵으로 보수 찾기. 시간 **평균 O(n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <unordered_map>
#include <vector>

using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> seen;
        for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
            auto complement = seen.find(target - nums[i]);
            if (complement != seen.end()) {
                return {complement->second, i};
            }
            seen[nums[i]] = i;
        }
        return {};
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> seen = new HashMap<>();
        for (int i = 0; i < nums.length; i++) {
            Integer complement = seen.get(target - nums[i]);
            if (complement != null) {
                return new int[]{complement, i};
            }
            seen.put(nums[i], i);
        }
        return new int[0];
    }
}
```

[목차로 돌아가기](#목차)

## 02. Valid Parentheses (LeetCode 20)

**난이도** 하 (Easy) · **유형** 문자열 · 스택

### 문제

괄호 문자열 s가 올바르게 닫혔는지 판별한다. 닫는 괄호는 최근에 열린 같은 종류의 괄호와 짝을 이뤄야 하며, 열린 괄호가 남으면 안 된다.

**제약 조건** 문자는 (, ), [, ], {, } 여섯 종류다. 1 ≤ s.length ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7874-L7970) · [LeetCode 문제](https://leetcode.com/problems/valid-parentheses/)

### 예시

**예시 1**

```text
입력
s = "()"

반환값
true
```

**예시 2**

```text
입력
s = "()[]{}"

반환값
true
```

**예시 3**

```text
입력
s = "(]"

반환값
false
```

### Python 보일러플레이트

```python
class Solution:
    def isValid(self, s: str) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

여는 괄호를 쌓고 닫는 괄호가 나오면 스택 꼭대기에서 짝을 확인한다.

else 문의 누락된 콜론을 추가했다.

#### 풀이 1. 괄호 짝과 스택

시간 **O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7916-L7933)

```python
class Solution:
    def isValid(self, s: str) -> bool:
        # 여는 괄호를 쌓고 닫는 괄호가 나오면 스택 꼭대기에서 짝을 확인한다.
        stack = []
        closeToOpen = {
            ")":"(",
            "]":"[",
            "}":"{"
        }

        for c in s:
            if c in closeToOpen:
                if stack and stack[-1] == closeToOpen[c]:
                    stack.pop()
                else:
                    return False
            else:
                stack.append(c)

        return True if not stack else False
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 괄호 짝과 스택. 시간 **O(n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <string>
#include <unordered_map>
#include <vector>

using namespace std;

class Solution {
public:
    bool isValid(string s) {
        const unordered_map<char, char> opening{{')', '('}, {']', '['}, {'}', '{'}};
        vector<char> stack;
        for (char c : s) {
            auto match = opening.find(c);
            if (match == opening.end()) {
                stack.push_back(c);
            } else {
                if (stack.empty() || stack.back() != match->second) {
                    return false;
                }
                stack.pop_back();
            }
        }
        return stack.empty();
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public boolean isValid(String s) {
        Map<Character, Character> opening = Map.of(')', '(', ']', '[', '}', '{');
        Deque<Character> stack = new ArrayDeque<>();
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            Character match = opening.get(c);
            if (match == null) {
                stack.push(c);
            } else if (stack.isEmpty() || stack.pop().charValue() != match.charValue()) {
                return false;
            }
        }
        return stack.isEmpty();
    }
}
```

[목차로 돌아가기](#목차)

## 03. Best Time to Buy and Sell Stock (LeetCode 121)

**난이도** 하 (Easy) · **유형** 배열 · 두 포인터

### 문제

prices[i]가 i번째 날의 주가일 때, 하루에 사서 그보다 뒤의 하루에 한 번 팔아 얻을 수 있는 최대 이익을 반환한다. 이익을 낼 수 없으면 0을 반환한다.

**제약 조건** 가격 배열은 비어 있지 않다. 1 ≤ prices.length ≤ 10⁵, 0 ≤ prices[i] ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2511-L2574) · [LeetCode 문제](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

### 예시

**예시 1**

```text
입력
prices = [7,1,5,3,6,4]

반환값
5
```

**예시 2**

```text
입력
prices = [7,6,4,3,1]

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

매도 위치를 앞으로 보내며 이익을 계산한다. 더 낮은 가격을 만나면 그 위치를 새 매수 후보로 삼는다.

#### 풀이 1. 매수 후보와 매도 위치

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2551-L2564)

```python
from typing import List


class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        # 매도 위치를 앞으로 보내며 이익을 계산한다. 더 낮은 가격을 만나면 그 위치를 새 매수 후보로 삼는다.
        l,r = 0,1 # left = buy, right = sell
        maxP = 0

        while r < len(prices):
            # profitable?
            if prices[l] < prices[r]:
                profit = prices[r]-prices[l]
                maxP = max(maxP, profit)
            else:
                l = r
            r += 1

        return maxP
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 매수 후보와 매도 위치. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int buy = 0;
        int best = 0;
        for (int sell = 1; sell < static_cast<int>(prices.size()); ++sell) {
            if (prices[sell] > prices[buy]) {
                best = max(best, prices[sell] - prices[buy]);
            } else {
                buy = sell;
            }
        }
        return best;
    }
};
```

#### Java

```java
class Solution {
    public int maxProfit(int[] prices) {
        int buy = 0;
        int best = 0;
        for (int sell = 1; sell < prices.length; sell++) {
            if (prices[sell] > prices[buy]) {
                best = Math.max(best, prices[sell] - prices[buy]);
            } else {
                buy = sell;
            }
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 04. Reverse Linked List (LeetCode 206)

**난이도** 하 (Easy) · **유형** 연결 리스트 · 포인터

### 문제

단일 연결 리스트의 next 방향을 모두 뒤집고 새 머리 노드를 반환한다.

**제약 조건** 빈 리스트가 주어질 수 있다. 노드 0~5,000개, −5,000 ≤ Node.val ≤ 5,000.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1934-L2024) · [LeetCode 문제](https://leetcode.com/problems/reverse-linked-list/)

### 예시

**예시 1**

```text
입력
head = [1,2,3,4,5]

반환값
[5,4,3,2,1]
```

**예시 2**

```text
입력
head = [1,2]

반환값
[2,1]
```

**예시 3**

```text
입력
head = []

반환값
[]
```

### Python 보일러플레이트

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def reverseList(self, head: ListNode) -> ListNode:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

다음 노드를 보관한 뒤 현재 노드의 next를 이전 노드로 바꾼다.

#### 풀이 1. 반복으로 링크 뒤집기

이전·현재 포인터로 링크를 한 개씩 뒤집는다.

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1974-L1985)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def reverseList(self, head: ListNode) -> ListNode:
        # 이전·현재 포인터로 링크를 한 개씩 뒤집는다.
        prev, curr = None, head

        while curr:
            # 미리 next 를 보관
            next = curr.next
            # 방향을 반대로 잇는다
            curr.next = prev
            # 한칸씩 이동
            prev = curr
            curr = next
        return prev
```

#### 풀이 2. 재귀로 뒷부분 먼저 뒤집기

꼬리까지 재귀 호출한 뒤 돌아오면서 링크를 반대로 잇는다.

시간 **O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1992-L2005)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def reverseList(self, head: ListNode) -> ListNode:
        # 꼬리까지 재귀 호출한 뒤 돌아오면서 링크를 반대로 잇는다.
        # base case
        if not head:
            return None

        newHead = head
        if head.next:
            newHead = self.reverseList(head.next)
            # 거꾸로
            head.next.next = head
        # head 가 첫번째 노드면 null 로
        head.next = None

        return newHead
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 반복으로 링크 뒤집기. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
// ListNode는 채점 환경이 제공한다.
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* previous = nullptr;
        while (head) {
            ListNode* next = head->next;
            head->next = previous;
            previous = head;
            head = next;
        }
        return previous;
    }
};
```

#### Java

```java
// ListNode는 채점 환경이 제공한다.
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode previous = null;
        while (head != null) {
            ListNode next = head.next;
            head.next = previous;
            previous = head;
            head = next;
        }
        return previous;
    }
}
```

[목차로 돌아가기](#목차)

## 05. Merge Two Sorted Lists (LeetCode 21)

**난이도** 하 (Easy) · **유형** 연결 리스트 · 두 포인터

### 문제

비내림차순으로 정렬된 단일 연결 리스트 두 개의 노드를 이어 붙여, 하나의 정렬된 리스트 머리를 반환한다.

**제약 조건** 각 리스트는 비어 있을 수 있다. 두 리스트의 전체 노드 수는 0~50개, −100 ≤ Node.val ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1518-L1600) · [LeetCode 문제](https://leetcode.com/problems/merge-two-sorted-lists/)

### 예시

**예시 1**

```text
입력
list1 = [1,2,4], list2 = [1,3,4]

반환값
[1,1,2,3,4,4]
```

**예시 2**

```text
입력
list1 = [], list2 = []

반환값
[]
```

**예시 3**

```text
입력
list1 = [], list2 = [0]

반환값
[0]
```

### Python 보일러플레이트

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def mergeTwoLists(self, l1: ListNode, l2: ListNode) -> ListNode:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

두 리스트의 머리 중 값이 작은 노드를 결과 꼬리에 붙이고, 한쪽이 비면 남은 리스트를 그대로 잇는다.

#### 풀이 1. 더미 머리와 두 포인터

시간 **O(m + n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1561-L1579)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def mergeTwoLists(self, l1: ListNode, l2: ListNode) -> ListNode:
        # 두 리스트의 머리 중 값이 작은 노드를 결과 꼬리에 붙이고, 한쪽이 비면 남은 리스트를 그대로 잇는다.
        dummy = ListNode()
        tail = dummy

        while l1 and l2:
            if l1.val < l2.val:
                tail.next = l1
                l1 = l1.next
            else:
                tail.next = l2
                l2 = l2.next
            tail = tail.next

        if l1:
            tail.next = l1
        elif l2:
            tail.next = l2

        return dummy.next
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 더미 머리와 두 포인터. 시간 **O(m + n)** · 추가 공간 **O(1)**.

#### C++

```cpp
// ListNode는 채점 환경이 제공한다.
class Solution {
public:
    ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) {
        ListNode dummy;
        ListNode* tail = &dummy;
        while (list1 && list2) {
            if (list1->val < list2->val) {
                tail->next = list1;
                list1 = list1->next;
            } else {
                tail->next = list2;
                list2 = list2->next;
            }
            tail = tail->next;
        }
        tail->next = list1 ? list1 : list2;
        return dummy.next;
    }
};
```

#### Java

```java
// ListNode는 채점 환경이 제공한다.
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode();
        ListNode tail = dummy;
        while (list1 != null && list2 != null) {
            if (list1.val < list2.val) {
                tail.next = list1;
                list1 = list1.next;
            } else {
                tail.next = list2;
                list2 = list2.next;
            }
            tail = tail.next;
        }
        tail.next = list1 != null ? list1 : list2;
        return dummy.next;
    }
}
```

[목차로 돌아가기](#목차)

## 06. Contains Duplicate (LeetCode 217)

**난이도** 하 (Easy) · **유형** 배열 · 해시 집합

### 문제

정수 배열 nums에서 같은 값이 두 번 이상 등장하는지 반환한다.

**제약 조건** 배열은 비어 있지 않다. 1 ≤ nums.length ≤ 10⁵, −10⁹ ≤ nums[i] ≤ 10⁹.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19003-L19061) · [LeetCode 문제](https://leetcode.com/problems/contains-duplicate/)

### 예시

**예시 1**

```text
입력
nums = [1,2,3,1]

반환값
true
```

**예시 2**

```text
입력
nums = [1,2,3,4]

반환값
false
```

**예시 3**

```text
입력
nums = [1,1,1,3,3,4,3,2,4,2]

반환값
true
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def containsDuplicate(self, nums: List[int]) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

원소를 집합에 넣기 전에 이미 들어 있는지 확인한다.

#### 풀이 1. 이미 본 값 기록

시간 **평균 O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19035-L19041)

```python
from typing import List


class Solution:
    def containsDuplicate(self, nums: List[int]) -> bool:
        # 원소를 집합에 넣기 전에 이미 들어 있는지 확인한다.
        hashset = set()
        for n in nums:
            if n in hashset:
                return True
            hashset.add(n)
        return False
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 이미 본 값 기록. 시간 **평균 O(n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <unordered_set>
#include <vector>

using namespace std;

class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        unordered_set<int> seen;
        for (int value : nums) {
            if (!seen.insert(value).second) {
                return true;
            }
        }
        return false;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();
        for (int value : nums) {
            if (!seen.add(value)) {
                return true;
            }
        }
        return false;
    }
}
```

[목차로 돌아가기](#목차)

## 07. Valid Anagram (LeetCode 242)

**난이도** 하 (Easy) · **유형** 문자열 · 빈도표

### 문제

문자열 t가 s의 애너그램인지 반환한다. 애너그램은 원래 문자열의 문자와 각 문자의 개수를 그대로 유지하면서 순서를 바꾼 문자열이다.

**제약 조건** 기본 입력은 영문 소문자로 이루어진다. 1 ≤ s.length, t.length ≤ 5 × 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19875-L19952) · [LeetCode 문제](https://leetcode.com/problems/valid-anagram/)

### 예시

**예시 1**

```text
입력
s = "anagram", t = "nagaram"

반환값
true
```

**예시 2**

```text
입력
s = "rat", t = "car"

반환값
false
```

### Python 보일러플레이트

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

두 문자열을 각각 세고 모든 문자의 빈도가 같은지 확인한다.

풀이 1에서 t 문자 빈도가 t의 해시맵을 읽도록 고쳤다. 원문이 한 줄로 언급한 Counter 및 정렬 풀이도 각각 제출 형태로 옮겼다.

#### 풀이 1. 두 빈도표 비교

두 해시맵의 문자 빈도를 비교한다. k는 문자 종류 수다.

시간 **평균 O(m + n)** · 추가 공간 **O(k)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19883-L19893)

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        # 두 해시맵의 문자 빈도를 비교한다. k는 문자 종류 수다.
        if len(s) != len(t):
            return False
        countS,countT = {},{}
        for i in range(len(s)):
            countS[s[i]] = 1 + countS.get(s[i],0)
            countT[t[i]] = 1 + countT.get(t[i],0)
        for c in countS:
            if countS[c] != countT.get(c,0):
                return False
        return True
```

#### 풀이 2. Counter 비교

표준 라이브러리로 동일한 빈도 비교를 수행한다.

시간 **평균 O(m + n)** · 추가 공간 **O(k)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19894)

```python
from collections import Counter


class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        # 문자의 등장 횟수를 센 뒤 두 빈도표를 비교한다.
        return Counter(s) == Counter(t)
```

#### 풀이 3. 각 문자열을 정렬한 뒤 비교

정렬된 두 문자 배열이 같으면 애너그램이다.

시간 **O(m log m + n log n)** · 추가 공간 **O(m + n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19895-L19896)

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        # 정렬된 문자 배열을 비교한다.
        return sorted(s) == sorted(t)
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 두 빈도표 비교. 시간 **평균 O(m + n)** · 추가 공간 **O(k)**.

풀이 1과 Counter 풀이의 복잡도는 같다. 두 빈도표를 직접 관리하는 풀이 1을 옮겼다.

#### C++

```cpp
#include <string>
#include <unordered_map>

using namespace std;

class Solution {
public:
    bool isAnagram(string s, string t) {
        if (s.size() != t.size()) {
            return false;
        }
        unordered_map<char, int> first, second;
        for (int i = 0; i < static_cast<int>(s.size()); ++i) {
            ++first[s[i]];
            ++second[t[i]];
        }
        return first == second;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }
        Map<Character, Integer> first = new HashMap<>();
        Map<Character, Integer> second = new HashMap<>();
        for (int i = 0; i < s.length(); i++) {
            first.merge(s.charAt(i), 1, Integer::sum);
            second.merge(t.charAt(i), 1, Integer::sum);
        }
        return first.equals(second);
    }
}
```

[목차로 돌아가기](#목차)

## 08. Longest Substring Without Repeating Characters (LeetCode 3)

**난이도** 중 (Medium) · **유형** 문자열 · 슬라이딩 윈도우

### 문제

문자열 s에서 서로 같은 문자가 없는 가장 긴 연속 부분 문자열의 길이를 반환한다.

**제약 조건** 빈 문자열이 주어질 수 있다. 영문자, 숫자, 기호와 공백이 포함될 수 있다. 0 ≤ s.length ≤ 5 × 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2369-L2437) · [LeetCode 문제](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

### 예시

**예시 1**

```text
입력
s = "abcabcbb"

반환값
3
```

**예시 2**

```text
입력
s = "bbbbb"

반환값
1
```

**예시 3**

```text
입력
s = "pwwkew"

반환값
3
```

### Python 보일러플레이트

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

새 문자가 이미 창 안에 있는 동안 왼쪽 문자를 제거한다. 중복이 없는 창을 만들 때마다 최대 길이를 갱신한다.

#### 풀이 1. 집합을 이용한 가변 윈도우

시간 **평균 O(n)** · 추가 공간 **O(min(n, k)), k는 문자 종류 수**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2414-L2427)

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        # 새 문자가 이미 창 안에 있는 동안 왼쪽 문자를 제거한다. 중복이 없는 창을 만들 때마다 최대 길이를 갱신한다.
        charSet = set()
        l = 0
        res = 0

        for  r in range(len(s)):
            # 새 글자가 이미 존재하면 l 을 셋에서 제거하고 움직인다
            while s[r] in charSet:
                charSet.remove(s[l])
                l += 1
            charSet.add(s[r])
            res = max(res, r-l+1)

        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 집합을 이용한 가변 윈도우. 시간 **평균 O(n)** · 추가 공간 **O(min(n, k)), k는 문자 종류 수**.

#### C++

```cpp
#include <algorithm>
#include <string>
#include <unordered_set>

using namespace std;

class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        unordered_set<char> window;
        int best = 0;
        int left = 0;
        for (int right = 0; right < static_cast<int>(s.size()); ++right) {
            while (window.count(s[right])) {
                window.erase(s[left++]);
            }
            window.insert(s[right]);
            best = max(best, right - left + 1);
        }
        return best;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int lengthOfLongestSubstring(String s) {
        Set<Character> window = new HashSet<>();
        int best = 0;
        int left = 0;
        for (int right = 0; right < s.length(); right++) {
            char added = s.charAt(right);
            while (window.contains(added)) {
                window.remove(s.charAt(left++));
            }
            window.add(added);
            best = Math.max(best, right - left + 1);
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 09. 3Sum (LeetCode 15)

**난이도** 중 (Medium) · **유형** 정렬 · 두 포인터

### 문제

정수 배열에서 서로 다른 세 인덱스의 값 합이 0인 모든 삼중항을 반환한다. 결과에 같은 값 조합을 한 번만 넣는다.

**제약 조건** 값이 중복될 수 있으며 삼중항과 결과 목록의 순서는 자유다. 0 ≤ nums.length ≤ 3,000, −10⁵ ≤ nums[i] ≤ 10⁵.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L800-L893) · [LeetCode 문제](https://leetcode.com/problems/3sum/)

### 예시

**예시 1**

```text
입력
nums = [-1,0,1,2,-1,-4]

반환값
[[-1,-1,2],[-1,0,1]]
```

**예시 2**

```text
입력
nums = []

반환값
[]
```

**예시 3**

```text
입력
nums = [0]

반환값
[]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def threeSum(self, nums: List[int]) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

하나를 고정하고 남은 구간을 두 포인터로 좁힌다. 고정 값과 해를 찾은 직후의 중복 값을 건너뛴다.

#### 풀이 1. 정렬 후 세 수 탐색

시간 **O(n²)** · 추가 공간 **정렬 구현에 따라 최대 O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L838-L859)

```python
from typing import List


class Solution:
    def threeSum(self, nums: List[int]) -> List[List[int]]:
        # 하나를 고정하고 남은 구간을 두 포인터로 좁힌다. 고정 값과 해를 찾은 직후의 중복 값을 건너뛴다.
        res = []
        nums.sort()

        for i, a in enumerate(nums):
            if i > 0 and a == nums[i - 1]:
                continue

            l, r = i + 1, len(nums) - 1
            while l < r:
                threeSum = a + nums[l] + nums[r]
                if threeSum > 0:
                    r -= 1
                elif threeSum < 0:
                    l += 1
                else: # 정답
                    res.append([a, nums[l], nums[r]])
                    l += 1
                    while nums[l] == nums[l - 1] and l < r:
                        l += 1
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 정렬 후 세 수 탐색. 시간 **O(n²)** · 추가 공간 **정렬 구현에 따라 최대 O(n)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        vector<vector<int>> result;
        int n = static_cast<int>(nums.size());
        for (int i = 0; i + 2 < n; ++i) {
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }
            int left = i + 1;
            int right = n - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                if (sum > 0) {
                    --right;
                } else if (sum < 0) {
                    ++left;
                } else {
                    result.push_back({nums[i], nums[left], nums[right]});
                    ++left;
                    while (left < right && nums[left] == nums[left - 1]) {
                        ++left;
                    }
                }
            }
        }
        return result;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        for (int i = 0; i + 2 < nums.length; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }
            int left = i + 1;
            int right = nums.length - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                if (sum > 0) {
                    right--;
                } else if (sum < 0) {
                    left++;
                } else {
                    result.add(List.of(nums[i], nums[left], nums[right]));
                    left++;
                    while (left < right && nums[left] == nums[left - 1]) {
                        left++;
                    }
                }
            }
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 10. Group Anagrams (LeetCode 49)

**난이도** 중 (Medium) · **유형** 문자열 · 해시맵

### 문제

문자열 배열 strs에서 서로 애너그램인 문자열들을 같은 그룹으로 묶어 반환한다. 그룹 순서와 그룹 내부 순서는 자유다.

**제약 조건** 영문 소문자만 들어 있으며 빈 문자열도 원소가 될 수 있다. 1 ≤ strs.length ≤ 10⁴, 0 ≤ strs[i].length ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4325-L4418) · [LeetCode 문제](https://leetcode.com/problems/group-anagrams/)

### 예시

**예시 1**

```text
입력
strs = ["eat","tea","tan","ate","nat","bat"]

반환값
[["bat"],["nat","tan"],["ate","eat","tea"]]
```

**예시 2**

```text
입력
strs = [""]

반환값
[[""]]
```

**예시 3**

```text
입력
strs = ["a"]

반환값
[["a"]]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def groupAnagrams(self, strs: List[str]) -> List[List[str]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

각 단어의 26개 문자 빈도를 계산해 같은 벡터를 가진 단어들을 묶는다.

반환 형식에 맞춰 값 뷰를 리스트로 변환했다.

#### 풀이 1. 문자 빈도 벡터를 키로 사용

시간 **평균 O(L + 26n), L은 전체 문자 수** · 추가 공간 **O(26g + n), g는 그룹 수, 그룹화 중 참조 포함**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4362-L4369)

```python
from typing import List


from collections import defaultdict


class Solution:
    def groupAnagrams(self, strs: List[str]) -> List[List[str]]:
        # 각 단어의 26개 문자 빈도를 계산해 같은 벡터를 가진 단어들을 묶는다.
        res = defaultdict(list) # mapping charCount to list of Anagrams
        for s in strs:
            count = [0] * 26 # a to z
            for c in s:
                count[ord(c)-ord("a")] += 1
            res[tuple(count)].append(s) # 파이썬에선 리스트가 키가 될 수 없음
        return list(res.values())
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 문자 빈도 벡터를 키로 사용. 시간 **평균 O(L + 26n), L은 전체 문자 수** · 추가 공간 **O(26g + n), g는 그룹 수, 그룹화 중 참조 포함**.

#### C++

```cpp
#include <array>
#include <string>
#include <unordered_map>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        unordered_map<string, vector<string>> groups;
        for (const string& word : strs) {
            array<int, 26> count{};
            for (char c : word) {
                ++count[c - 'a'];
            }
            string key;
            for (int frequency : count) {
                key += to_string(frequency) + "#";
            }
            groups[key].push_back(word);
        }
        vector<vector<string>> result;
        for (auto& entry : groups) {
            result.push_back(move(entry.second));
        }
        return result;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();
        for (String word : strs) {
            int[] count = new int[26];
            for (int i = 0; i < word.length(); i++) {
                count[word.charAt(i) - 'a']++;
            }
            String key = Arrays.toString(count);
            groups.computeIfAbsent(key, ignored -> new ArrayList<>()).add(word);
        }
        return new ArrayList<>(groups.values());
    }
}
```

[목차로 돌아가기](#목차)

## 11. Longest Consecutive Sequence (LeetCode 128)

**난이도** 중 (Medium) · **유형** 배열 · 해시 집합

### 문제

정렬되지 않은 정수 배열 nums에서 값이 1씩 증가하는 연속 수열의 최대 길이를 반환한다. 원래 배열에서의 위치는 상관없다.

**제약 조건** 빈 배열과 중복 원소가 가능하며 O(n) 시간 풀이가 요구된다. 0 ≤ nums.length ≤ 10⁵, −10⁹ ≤ nums[i] ≤ 10⁹.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2575-L2646) · [LeetCode 문제](https://leetcode.com/problems/longest-consecutive-sequence/)

### 예시

**예시 1**

```text
입력
nums = [100,4,200,1,3,2]

반환값
4
```

**예시 2**

```text
입력
nums = [0,3,7,2,5,8,4,6,0,1]

반환값
9
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def longestConsecutive(self, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

중복을 제거한 뒤 x − 1이 없는 x에서만 연속 길이를 센다.

중복 시작점의 재탐색을 막기 위해 원문이 만든 집합을 순회하도록 고쳤다.

#### 풀이 1. 연속 수열의 시작점에서만 탐색

시간 **평균 O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2611-L2622)

```python
from typing import List


class Solution:
    def longestConsecutive(self, nums: List[int]) -> int:
        # 중복을 제거한 뒤 x − 1이 없는 x에서만 연속 길이를 센다.
        numSet = set(nums)
        longest = 0

        for n in numSet:
            # check if it's the start of a sequence
            if (n-1) not in numSet:
                length = 0
                while (n+length) in numSet:
                    length += 1
                longest = max(longest, length)
        return longest
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 연속 수열의 시작점에서만 탐색. 시간 **평균 O(n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <algorithm>
#include <unordered_set>
#include <vector>

using namespace std;

class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> values(nums.begin(), nums.end());
        int best = 0;
        for (int value : values) {
            if (values.count(value - 1)) {
                continue;
            }
            int length = 1;
            while (values.count(value + length)) {
                ++length;
            }
            best = max(best, length);
        }
        return best;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int longestConsecutive(int[] nums) {
        Set<Integer> values = new HashSet<>();
        for (int value : nums) {
            values.add(value);
        }
        int best = 0;
        for (int value : values) {
            if (values.contains(value - 1)) {
                continue;
            }
            int length = 1;
            while (values.contains(value + length)) {
                length++;
            }
            best = Math.max(best, length);
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 12. Product of Array Except Self (LeetCode 238)

**난이도** 중 (Medium) · **유형** 배열 · 누적 곱

### 문제

각 i에 대해 nums[i]를 제외한 나머지 원소의 곱을 담은 배열을 반환한다.

**제약 조건** 원소가 두 개 이상이다. 나눗셈을 사용하지 않고 O(n) 시간에 풀어야 한다. 누적 곱과 결과는 32비트 정수 범위에 들어간다. 2 ≤ nums.length ≤ 10⁵, −30 ≤ nums[i] ≤ 30.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11262-L11367) · [LeetCode 문제](https://leetcode.com/problems/product-of-array-except-self/)

### 예시

**예시 1**

```text
입력
nums = [1,2,3,4]

반환값
[24,12,8,6]
```

**예시 2**

```text
입력
nums = [-1,1,0,-3,3]

반환값
[0,0,9,0,0]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

왼쪽 누적 곱을 결과 배열에 기록하고 오른쪽에서 훑으며 오른쪽 누적 곱을 곱한다.

#### 풀이 1. 접두 곱과 접미 곱

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11306-L11318)

```python
from typing import List


class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        # 왼쪽 누적 곱을 결과 배열에 기록하고 오른쪽에서 훑으며 오른쪽 누적 곱을 곱한다.
        res = [1] * (len(nums))
        prefix = 1
        # 일단 프리픽스 계산
        for i in range(len(nums)):
            res[i] = prefix
            prefix *= nums[i]
        postfix = 1
        # 포스트픽스 계산하며 곱함
        for i in range(len(nums)-1, -1, -1):
            res[i] *= postfix
            postfix *= nums[i]
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 접두 곱과 접미 곱. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        vector<int> result(n);
        int prefix = 1;
        for (int i = 0; i < n; ++i) {
            result[i] = prefix;
            prefix *= nums[i];
        }
        int suffix = 1;
        for (int i = n - 1; i >= 0; --i) {
            result[i] *= suffix;
            suffix *= nums[i];
        }
        return result;
    }
};
```

#### Java

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int[] result = new int[nums.length];
        int prefix = 1;
        for (int i = 0; i < nums.length; i++) {
            result[i] = prefix;
            prefix *= nums[i];
        }
        int suffix = 1;
        for (int i = nums.length - 1; i >= 0; i--) {
            result[i] *= suffix;
            suffix *= nums[i];
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 13. Maximum Subarray (LeetCode 53)

**난이도** 중 (Medium) · **유형** 배열 · 동적 계획법

### 문제

정수 배열 nums의 비어 있지 않은 연속 부분 배열 중 합이 최대인 경우의 합을 반환한다.

**제약 조건** 배열에는 음수만 들어 있을 수도 있다. 1 ≤ nums.length ≤ 10⁵, −10⁴ ≤ nums[i] ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1017-L1095) · [LeetCode 문제](https://leetcode.com/problems/maximum-subarray/)

### 예시

**예시 1**

```text
입력
nums = [-2,1,-3,4,-1,2,1,-5,4]

반환값
6
```

**예시 2**

```text
입력
nums = [1]

반환값
1
```

**예시 3**

```text
입력
nums = [5,4,-1,7,8]

반환값
23
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def maxSubArray(self, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

이전 위치까지의 누적 합이 음수면 현재 위치에서 새 부분 배열을 시작한다.

최댓값 갱신에서 현재 합을 가리키도록 변수명을 고쳤다.

#### 풀이 1. 카데인 알고리즘

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1083-L1093)

```python
from typing import List


class Solution:
    def maxSubArray(self, nums: List[int]) -> int:
        # 이전 위치까지의 누적 합이 음수면 현재 위치에서 새 부분 배열을 시작한다.
        maxSub = nums[0]
        curSum = 0

        for n in nums:
            if curSum < 0:
                curSum = 0
            curSum += n
            maxSub = max(maxSub, curSum)
        return maxSub
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 카데인 알고리즘. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int best = nums[0];
        int current = 0;
        for (int value : nums) {
            current = max(0, current) + value;
            best = max(best, current);
        }
        return best;
    }
};
```

#### Java

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int best = nums[0];
        int current = 0;
        for (int value : nums) {
            current = Math.max(0, current) + value;
            best = Math.max(best, current);
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 14. Merge Intervals (LeetCode 56)

**난이도** 중 (Medium) · **유형** 정렬 · 구간

### 문제

닫힌 구간 배열 intervals에서 서로 겹치는 구간을 모두 합쳐, 전체 범위를 덮는 서로 겹치지 않는 구간들을 반환한다.

**제약 조건** 각 구간의 시작은 끝 이하이며, 끝점만 접해도 겹치는 구간이다. 1 ≤ intervals.length ≤ 10⁴, 0 ≤ start ≤ end ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4516-L4620) · [LeetCode 문제](https://leetcode.com/problems/merge-intervals/)

### 예시

**예시 1**

```text
입력
intervals = [[1,3],[2,6],[8,10],[15,18]]

반환값
[[1,6],[8,10],[15,18]]
```

**예시 2**

```text
입력
intervals = [[1,4],[4,5]]

반환값
[[1,5]]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def merge(self, intervals: List[List[int]]) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

시작점 순서로 훑으며 마지막 결과 구간과 겹치면 그 끝을 늘린다.

#### 풀이 1. 시작점 정렬과 순차 병합

시간 **O(n log n)** · 추가 공간 **정렬 및 슬라이스에 따라 최대 O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4555-L4568)

```python
from typing import List


class Solution:
    def merge(self, intervals: List[List[int]]) -> List[List[int]]:
        # 시작점 순서로 훑으며 마지막 결과 구간과 겹치면 그 끝을 늘린다.
        # 시작값으로 정렬
        intervals.sort(key = lambda i : i[0])
        output = [intervals[0]]

        for start, end in intervals[1:]:
            # 가장 최근에 들어간 구간의 끝값
            lastEnd = output[-1][1]

            if start <= lastEnd: # 겹친다 - 둘 중 끝이 더 나중인 쪽으로 세팅
                output[-1][1] = max(lastEnd,end)
            else:
                output.append([start,end])
        return output
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 시작점 정렬과 순차 병합. 시간 **O(n log n)** · 추가 공간 **정렬 및 슬라이스에 따라 최대 O(n)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end());
        vector<vector<int>> result;
        for (const auto& interval : intervals) {
            if (!result.empty() && interval[0] <= result.back()[1]) {
                result.back()[1] = max(result.back()[1], interval[1]);
            } else {
                result.push_back(interval);
            }
        }
        return result;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals, Comparator.comparingInt(interval -> interval[0]));
        List<int[]> result = new ArrayList<>();
        for (int[] interval : intervals) {
            int[] last = result.isEmpty() ? null : result.get(result.size() - 1);
            if (last != null && interval[0] <= last[1]) {
                last[1] = Math.max(last[1], interval[1]);
            } else {
                result.add(interval.clone());
            }
        }
        return result.toArray(new int[0][]);
    }
}
```

[목차로 돌아가기](#목차)

## 15. Search a 2D Matrix (LeetCode 74)

**난이도** 중 (Medium) · **유형** 이진 탐색 · 행렬

### 문제

정수 행렬 matrix에 target이 있는지 반환한다. 각 행은 비내림차순이며 둘째 행부터 첫 원소가 직전 행의 마지막 원소보다 크다.

**제약 조건** 1 ≤ m, n ≤ 100, 원소와 target은 −10⁴ 이상 10⁴ 이하. O(log(m × n)) 시간에 풀어야 한다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L56-L229) · [LeetCode 문제](https://leetcode.com/problems/search-a-2d-matrix/)

### 예시

**예시 1**

```text
입력
matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3

반환값
true
```

**예시 2**

```text
입력
matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 13

반환값
false
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def searchMatrix(self, matrix: List[List[int]], target: int) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

후보 행을 먼저 찾고, 그 행 안에서 target을 다시 이진 탐색한다.

풀이 2의 누락된 닫는 괄호를 보완했다. 두 버전의 효율은 같다.

#### 풀이 1. 두 경계의 합으로 중간 인덱스 계산

행을 찾은 뒤 해당 행에서 열을 찾는다.

시간 **O(log(m × n))** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L98-L124)

```python
from typing import List


class Solution:
    def searchMatrix(self, matrix: List[List[int]], target: int) -> bool:
        # 행을 찾은 뒤 해당 행에서 열을 찾는다.
        ROWS, COLS = len(matrix), len(matrix[0])

        top, bot = 0, ROWS - 1
        while top <= bot:
            row = (top + bot) // 2
            if target > matrix[row][-1]:
                top = row + 1
            elif target < matrix[row][0]:
                bot = row - 1
            else:
                break

        if not (top <= bot):
            return False
        row = (top + bot) // 2
        l, r = 0, COLS - 1
        while l <= r:
            m = (l + r) // 2
            if target > matrix[row][m]:
                l = m + 1
            elif target < matrix[row][m]:
                r = m - 1
            else:
                return True
        return False
```

#### 풀이 2. 왼쪽 경계에 두 인덱스 차이의 절반을 더해 계산

같은 두 탐색을 진행하며 중간 인덱스 계산식만 바뀐다.

시간 **O(log(m × n))** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L200-L227)

```python
from typing import List


class Solution:
    def searchMatrix(self, matrix: List[List[int]], target: int) -> bool:
        # 같은 두 탐색을 진행하며 중간 인덱스 계산식만 바뀐다.
        ROWS, COLS = len(matrix), len(matrix[0])

        top,bot = 0,ROWS-1
        while top<=bot:
            row = top + (bot-top)//2
            if target > matrix[row][-1]:
                top = row+1
            elif target < matrix[row][0]:
                bot = row-1
            else:
                break

        if not (top<=bot):
            return False
        row = top + (bot-top)//2
        l,r = 0,COLS-1
        while l<=r:
            m = l+(r-l)//2
            if target > matrix[row][m]:
                l = m+1
            elif target < matrix[row][m]:
                r = m-1
            else:
                return True

        return False
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 왼쪽 경계에 두 인덱스 차이의 절반을 더해 계산. 시간 **O(log(m × n))** · 추가 공간 **O(1)**.

풀이 1과 2는 복잡도가 같다. 중간 인덱스를 구간의 왼쪽 경계 기준으로 계산하는 풀이 2를 옮겼다. 원문 Java의 계단식 탐색은 최악 시간 O(m + n)이다.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int top = 0;
        int bottom = static_cast<int>(matrix.size()) - 1;
        while (top <= bottom) {
            int row = top + (bottom - top) / 2;
            if (target > matrix[row].back()) {
                top = row + 1;
            } else if (target < matrix[row].front()) {
                bottom = row - 1;
            } else {
                break;
            }
        }
        if (top > bottom) {
            return false;
        }
        const auto& candidate = matrix[top + (bottom - top) / 2];
        int left = 0;
        int right = static_cast<int>(candidate.size()) - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (target > candidate[mid]) {
                left = mid + 1;
            } else if (target < candidate[mid]) {
                right = mid - 1;
            } else {
                return true;
            }
        }
        return false;
    }
};
```

#### Java

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int top = 0;
        int bottom = matrix.length - 1;
        int lastColumn = matrix[0].length - 1;
        while (top <= bottom) {
            int row = top + (bottom - top) / 2;
            if (target > matrix[row][lastColumn]) {
                top = row + 1;
            } else if (target < matrix[row][0]) {
                bottom = row - 1;
            } else {
                break;
            }
        }
        if (top > bottom) {
            return false;
        }
        int[] candidate = matrix[top + (bottom - top) / 2];
        int left = 0;
        int right = lastColumn;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (target > candidate[mid]) {
                left = mid + 1;
            } else if (target < candidate[mid]) {
                right = mid - 1;
            } else {
                return true;
            }
        }
        return false;
    }
}
```

[목차로 돌아가기](#목차)

## 16. Search in Rotated Sorted Array (LeetCode 33)

**난이도** 중 (Medium) · **유형** 이진 탐색 · 회전 배열

### 문제

서로 다른 정수가 오름차순으로 정렬된 뒤 회전했을 수 있는 배열 nums에서 target의 인덱스를 반환한다. 없으면 −1을 반환한다.

**제약 조건** 배열은 비어 있지 않으며 O(log n) 시간이 요구된다. 1 ≤ nums.length ≤ 5,000, −10⁴ ≤ nums[i], target ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2817-L2923) · [LeetCode 문제](https://leetcode.com/problems/search-in-rotated-sorted-array/)

### 예시

**예시 1**

```text
입력
nums = [4,5,6,7,0,1,2], target = 0

반환값
4
```

**예시 2**

```text
입력
nums = [4,5,6,7,0,1,2], target = 3

반환값
-1
```

**예시 3**

```text
입력
nums = [1], target = 0

반환값
-1
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def search(self, nums: List[int], target: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

항상 정렬된 절반을 판별할 수 있다. target이 그 절반의 값 범위에 드는지 확인해 다음 범위를 고른다.

매개변수 구분자, 분기문의 콜론, 중간 인덱스 반환명을 고쳤다.

#### 풀이 1. 정렬된 절반 판별

시간 **O(log n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2864-L2886)

```python
from typing import List


class Solution:
    def search(self, nums: List[int], target: int) -> int:
        # 항상 정렬된 절반을 판별할 수 있다. target이 그 절반의 값 범위에 드는지 확인해 다음 범위를 고른다.
        l,r = 0,len(nums)-1

        while l<=r:
            m = l+(r-l)//2
            if target == nums[m]:
                return m

            # left sorted portion
            if nums[m] >= nums[l]:
                # 정렬된 오른쪽 or 정렬 안된 오른쪽
                if target > nums[m] or target < nums[l]:
                    l = m+1
                else:
                    r = m-1
            # right sorted portion
            else:
                # 정렬된 왼쪽 or 정렬 안된 왼쪽
                if target < nums[m] or target > nums[r]:
                    r = m-1
                else:
                    l = m+1
        return -1
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 정렬된 절반 판별. 시간 **O(log n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    int search(vector<int>& nums, int target) {
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                return mid;
            }
            if (nums[left] <= nums[mid]) {
                if (nums[left] <= target && target < nums[mid]) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return -1;
    }
};
```

#### Java

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                return mid;
            }
            if (nums[left] <= nums[mid]) {
                if (nums[left] <= target && target < nums[mid]) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return -1;
    }
}
```

[목차로 돌아가기](#목차)

## 17. Find First and Last Position of Element in Sorted Array (LeetCode 34)

**난이도** 중 (Medium) · **유형** 이진 탐색 · 경계 탐색

### 문제

비내림차순 배열 nums에서 target이 처음과 마지막으로 나타나는 인덱스를 [첫 위치, 끝 위치]로 반환한다. 없으면 [−1, −1]을 반환한다.

**제약 조건** 빈 배열이 가능하며 O(log n) 시간에 풀어야 한다. 0 ≤ nums.length ≤ 10⁵, −10⁹ ≤ nums[i], target ≤ 10⁹.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6363-L6435) · [LeetCode 문제](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)

### 예시

**예시 1**

```text
입력
nums = [5,7,7,8,8,10], target = 8

반환값
[3,4]
```

**예시 2**

```text
입력
nums = [5,7,7,8,8,10], target = 6

반환값
[-1,-1]
```

**예시 3**

```text
입력
nums = [], target = 0

반환값
[-1,-1]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

일치한 위치를 저장하고, 첫 위치를 찾을 땐 더 왼쪽을, 끝 위치를 찾을 땐 더 오른쪽을 확인한다.

탐색 양끝이 같을 때 마지막 한 칸도 확인하도록 반복 조건을 고쳤다.

#### 풀이 1. 왼쪽·오른쪽 경계를 따로 탐색

시간 **O(log n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6405-L6426)

```python
from typing import List


class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        # 일치한 위치를 저장하고, 첫 위치를 찾을 땐 더 왼쪽을, 끝 위치를 찾을 땐 더 오른쪽을 확인한다.
        left = self.binSearch(nums, target, True)
        right = self.binSearch(nums, target, False)
        return [left,right]

    # leftBias=[True/False], if false, res is right biased
    def binSearch(self, nums, target, leftBias):
        l,r = 0,len(nums)-1
        i = -1
        while l <= r:
            m = l+(r-l)//2
            if target > nums[m]:
                l = m+1
            elif target < nums[m]:
                r = m-1
            else:
                i = m
                if leftBias:
                    r = m-1
                else:
                    l = m+1
        return i
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 왼쪽·오른쪽 경계를 따로 탐색. 시간 **O(log n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    vector<int> searchRange(vector<int>& nums, int target) {
        return {boundary(nums, target, true), boundary(nums, target, false)};
    }

private:
    int boundary(const vector<int>& nums, int target, bool first) {
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;
        int found = -1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                found = mid;
                if (first) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return found;
    }
};
```

#### Java

```java
class Solution {
    public int[] searchRange(int[] nums, int target) {
        return new int[]{boundary(nums, target, true), boundary(nums, target, false)};
    }

    private int boundary(int[] nums, int target, boolean first) {
        int left = 0;
        int right = nums.length - 1;
        int found = -1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                found = mid;
                if (first) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return found;
    }
}
```

[목차로 돌아가기](#목차)

## 18. Number of Islands (LeetCode 200)

**난이도** 중 (Medium) · **유형** 그래프 · 격자 · BFS

### 문제

문자 '1'이 육지, '0'이 물인 격자에서 섬의 수를 구한다. 상하좌우로 연결된 육지는 하나의 섬이다.

**제약 조건** 격자는 비어 있지 않으며 대각선은 연결로 계산하지 않는다. 1 ≤ m, n ≤ 300.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2200-L2302) · [LeetCode 문제](https://leetcode.com/problems/number-of-islands/)

### 예시

**예시 1**

```text
입력
grid = [
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]

반환값
1
```

**예시 2**

```text
입력
grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]

반환값
3
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

미방문 육지를 발견하면 섬을 하나 세고, 그 위치에서 연결된 모든 육지를 BFS로 표시한다.

메서드 이름과 들여쓰기를 고쳤다. 이웃 좌표의 범위 검사와 육지 접근에서 인덱스 계산을 바로잡았다.

#### 풀이 1. 섬마다 너비 우선 탐색

시간 **O(mn)** · 추가 공간 **O(mn)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2242-L2268)

```python
from typing import List


import collections


class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        # 미방문 육지를 발견하면 섬을 하나 세고, 그 위치에서 연결된 모든 육지를 BFS로 표시한다.
        if not grid:
            return 0
        rows, cols = len(grid), len(grid[0])
        # 2d grid 도 괜찮다
        visit = set()
        islands = 0
        def bfs(r,c):
            q = collections.deque()
            visit.add((r,c))
            q.append((r,c))
            while q:
                row, col = q.popleft()
                directions = [[1,0],[-1,0],[0,1],[0,-1]]
                for dr,dc in directions:
                    r,c = row+dr, col+dc
                    if (r in range(rows) and c in range(cols) and
                        grid[r][c] == "1" and
                        (r,c) not in visit):
                        q.append((r,c))
                        visit.add((r,c))
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1" and (r,c) not in visit:
                    bfs(r,c)
                    islands += 1
        return islands
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 섬마다 너비 우선 탐색. 시간 **O(mn)** · 추가 공간 **O(mn)**.

#### C++

```cpp
#include <queue>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        int rows = static_cast<int>(grid.size());
        int cols = static_cast<int>(grid[0].size());
        vector<vector<bool>> visited(rows, vector<bool>(cols));
        const int directions[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int islands = 0;
        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                if (grid[r][c] != '1' || visited[r][c]) {
                    continue;
                }
                ++islands;
                queue<pair<int, int>> pending;
                pending.push({r, c});
                visited[r][c] = true;
                while (!pending.empty()) {
                    auto [row, col] = pending.front();
                    pending.pop();
                    for (const auto& direction : directions) {
                        int nr = row + direction[0];
                        int nc = col + direction[1];
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                            grid[nr][nc] == '1' && !visited[nr][nc]) {
                            visited[nr][nc] = true;
                            pending.push({nr, nc});
                        }
                    }
                }
            }
        }
        return islands;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int numIslands(char[][] grid) {
        int rows = grid.length;
        int cols = grid[0].length;
        boolean[][] visited = new boolean[rows][cols];
        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int islands = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] != '1' || visited[r][c]) {
                    continue;
                }
                islands++;
                Deque<int[]> pending = new ArrayDeque<>();
                pending.addLast(new int[]{r, c});
                visited[r][c] = true;
                while (!pending.isEmpty()) {
                    int[] cell = pending.removeFirst();
                    for (int[] direction : directions) {
                        int nr = cell[0] + direction[0];
                        int nc = cell[1] + direction[1];
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                                && grid[nr][nc] == '1' && !visited[nr][nc]) {
                            visited[nr][nc] = true;
                            pending.addLast(new int[]{nr, nc});
                        }
                    }
                }
            }
        }
        return islands;
    }
}
```

[목차로 돌아가기](#목차)

## 19. Course Schedule (LeetCode 207)

**난이도** 중 (Medium) · **유형** 유향 그래프 · DFS · 사이클

### 문제

0부터 numCourses − 1까지 번호가 붙은 과목이 있다. [a, b]가 과목 a 전에 b를 들어야 한다는 뜻일 때 모든 과목을 수강할 수 있는지 반환한다.

**제약 조건** 각 선수 조건은 과목 번호 두 개로 구성된다. 서로 연결되지 않은 과목도 있을 수 있다. 1 ≤ numCourses ≤ 10⁵, 0 ≤ prerequisites.length ≤ 5,000. 같은 선수 관계는 한 번만 주어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3875-L4037) · [LeetCode 문제](https://leetcode.com/problems/course-schedule/)

### 예시

**예시 1**

```text
입력
numCourses = 2, prerequisites = [[1,0]]

반환값
true
```

**예시 2**

```text
입력
numCourses = 2, prerequisites = [[1,0],[0,1]]

반환값
false
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

탐색 중인 과목을 다시 만나면 사이클이다. 성공적으로 확인한 과목의 선수 목록은 비워 재탐색을 줄인다.

딕셔너리 구문의 괄호를 고치고 긴 선수 과목 사슬을 위해 Python 재귀 한도를 확보했다.

#### 풀이 1. DFS의 현재 경로로 사이클 검출

시간 **O(V + E)** · 추가 공간 **O(V + E)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3929-L3952)

```python
from typing import List


from sys import getrecursionlimit, setrecursionlimit


class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        # 탐색 중인 과목을 다시 만나면 사이클이다. 성공적으로 확인한 과목의 선수 목록은 비워 재탐색을 줄인다.
        setrecursionlimit(max(getrecursionlimit(), numCourses + 128))
        preMap = {i:[] for i in range(numCourses)}
        for crs, pre in prerequisites:
            preMap[crs].append(pre)
        # visitSet = all course along the current DFS path
        visitSet = set()
        def dfs(crs):
            # 이미 방문함
            if crs in visitSet:
                return False
            # 선행과목 없음
            if preMap[crs] == []:
                return True
            visitSet.add(crs)
            for pre in preMap[crs]:
                if not dfs(pre): return False
            # 성공
            visitSet.remove(crs)
            preMap[crs] = []
            return True
        # 모든 과목에 대해 dfs 해야 함: 그래프가 하나로 연결돼있지 않을 수도 있음.
        for crs in range(numCourses):
            if not dfs(crs): return False # 하나라도 실패하면 false
        return True
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · DFS의 현재 경로로 사이클 검출. 시간 **O(V + E)** · 추가 공간 **O(V + E)**.

C++과 Java는 같은 DFS 사이클 검사를 명시적인 스택으로 구현했다. 탐색을 완료한 과목은 완료 상태로 표시한다.

#### C++

```cpp
#include <cstddef>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> required(numCourses);
        for (const auto& edge : prerequisites) {
            required[edge[0]].push_back(edge[1]);
        }
        // 0: 미방문, 1: 현재 경로, 2: 탐색 완료
        vector<int> state(numCourses);
        for (int course = 0; course < numCourses; ++course) {
            if (state[course] != 0) {
                continue;
            }
            vector<pair<int, size_t>> path{{course, 0}};
            state[course] = 1;
            while (!path.empty()) {
                auto& [current, nextIndex] = path.back();
                if (nextIndex == required[current].size()) {
                    state[current] = 2;
                    path.pop_back();
                    continue;
                }
                int next = required[current][nextIndex++];
                if (state[next] == 1) {
                    return false;
                }
                if (state[next] == 0) {
                    state[next] = 1;
                    path.push_back({next, 0});
                }
            }
        }
        return true;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<List<Integer>> required = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) {
            required.add(new ArrayList<>());
        }
        for (int[] edge : prerequisites) {
            required.get(edge[0]).add(edge[1]);
        }
        // 0: 미방문, 1: 현재 경로, 2: 탐색 완료
        int[] state = new int[numCourses];
        for (int course = 0; course < numCourses; course++) {
            if (state[course] != 0) {
                continue;
            }
            Deque<int[]> path = new ArrayDeque<>();
            path.push(new int[]{course, 0});
            state[course] = 1;
            while (!path.isEmpty()) {
                int[] frame = path.peek();
                List<Integer> neighbors = required.get(frame[0]);
                if (frame[1] == neighbors.size()) {
                    state[frame[0]] = 2;
                    path.pop();
                    continue;
                }
                int next = neighbors.get(frame[1]++);
                if (state[next] == 1) {
                    return false;
                }
                if (state[next] == 0) {
                    state[next] = 1;
                    path.push(new int[]{next, 0});
                }
            }
        }
        return true;
    }
}
```

[목차로 돌아가기](#목차)

## 20. Binary Tree Level Order Traversal (LeetCode 102)

**난이도** 중 (Medium) · **유형** 이진 트리 · BFS

### 문제

이진 트리의 값을 깊이별로 묶어, 각 깊이에서 왼쪽부터 오른쪽 순서로 반환한다.

**제약 조건** 빈 트리의 반환값은 빈 목록이다. 노드 0~2,000개, −1,000 ≤ Node.val ≤ 1,000.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6981-L7056) · [LeetCode 문제](https://leetcode.com/problems/binary-tree-level-order-traversal/)

### 예시

**예시 1**

```text
입력
root = [3,9,20,null,null,15,7]

반환값
[[3],[9,20],[15,7]]
```

**예시 2**

```text
입력
root = [1]

반환값
[[1]]
```

**예시 3**

```text
입력
root = []

반환값
[]
```

### Python 보일러플레이트

```python
from typing import List


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def levelOrder(self, root: TreeNode) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

한 반복에서 큐의 현재 크기만큼만 꺼내면 한 레벨씩 결과를 구성할 수 있다.

빈 루트를 처리하고, 비어 있는 자식을 큐에 넣어서 생기는 빈 레벨을 제거했다.

#### 풀이 1. 레벨별 너비 우선 탐색

시간 **O(n)** · 추가 공간 **O(w), w는 최대 레벨 너비**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7018-L7035)

```python
from typing import List


import collections


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def levelOrder(self, root: TreeNode) -> List[List[int]]:
        # 한 반복에서 큐의 현재 크기만큼만 꺼내면 한 레벨씩 결과를 구성할 수 있다.
        if not root:
            return []
        res = []

        q = collections.deque()
        q.append(root)

        while q:
            # 한 레벨씩 처리하기 위해
            qLen = len(q)
            level = []
            for i in range(qLen):
                node = q.popleft()
                if node:
                    level.append(node.val)
                    if node.left:
                        q.append(node.left)
                    if node.right:
                        q.append(node.right)
            res.append(level)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 레벨별 너비 우선 탐색. 시간 **O(n)** · 추가 공간 **O(w), w는 최대 레벨 너비**.

#### C++

```cpp
#include <queue>
#include <utility>
#include <vector>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    vector<vector<int>> levelOrder(TreeNode* root) {
        vector<vector<int>> result;
        if (!root) {
            return result;
        }
        queue<TreeNode*> pending;
        pending.push(root);
        while (!pending.empty()) {
            vector<int> level;
            for (int remaining = static_cast<int>(pending.size()); remaining > 0; --remaining) {
                TreeNode* node = pending.front();
                pending.pop();
                level.push_back(node->val);
                if (node->left) {
                    pending.push(node->left);
                }
                if (node->right) {
                    pending.push(node->right);
                }
            }
            result.push_back(move(level));
        }
        return result;
    }
};
```

#### Java

```java
import java.util.*;

// TreeNode는 채점 환경이 제공한다.
class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Deque<TreeNode> pending = new ArrayDeque<>();
        pending.addLast(root);
        while (!pending.isEmpty()) {
            List<Integer> level = new ArrayList<>();
            for (int remaining = pending.size(); remaining > 0; remaining--) {
                TreeNode node = pending.removeFirst();
                level.add(node.val);
                if (node.left != null) {
                    pending.addLast(node.left);
                }
                if (node.right != null) {
                    pending.addLast(node.right);
                }
            }
            result.add(level);
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 21. Maximum Depth of Binary Tree (LeetCode 104)

**난이도** 하 (Easy) · **유형** 이진 트리 · DFS · BFS

### 문제

이진 트리의 최대 깊이, 즉 루트에서 가장 깊은 잎까지의 경로에 있는 노드 수를 반환한다.

**제약 조건** 빈 트리의 깊이는 0이다. 노드 0~10⁴개, −100 ≤ Node.val ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12960-L13049) · [LeetCode 문제](https://leetcode.com/problems/maximum-depth-of-binary-tree/)

### 예시

**예시 1**

```text
입력
root = [3,9,20,null,null,15,7]

반환값
3
```

**예시 2**

```text
입력
root = [1,null,2]

반환값
2
```

### Python 보일러플레이트

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def maxDepth(self, root: TreeNode) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 노드의 깊이 기여분 1과 두 자식 중 더 깊은 쪽의 깊이를 합한다.

풀이 1은 편향 트리를 위해 재귀 한도를 확보했다. 풀이 2의 덱 메서드명과 풀이 3의 스택 원소 형태를 고쳤다.

#### 풀이 1. 재귀 DFS

양쪽 자식의 깊이를 재귀적으로 구한다.

시간 **O(n)** · 추가 공간 **O(h)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12993-L12996)

```python
from sys import getrecursionlimit, setrecursionlimit


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def maxDepth(self, root: TreeNode) -> int:
        # 양쪽 자식의 깊이를 재귀적으로 구한다.
        if getrecursionlimit() < 10_128:
            setrecursionlimit(10_128)
        if not root:
            return 0
        return 1+max(self.maxDepth(root.left), self.maxDepth(root.right))
```

#### 풀이 2. 레벨별 BFS

큐에 현재 레벨을 담고 레벨이 끝날 때마다 깊이를 더한다. w는 최대 너비다.

시간 **O(n)** · 추가 공간 **O(w)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13000-L13013)

```python
from collections import deque


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def maxDepth(self, root: TreeNode) -> int:
        # 큐에 현재 레벨을 담고 레벨이 끝날 때마다 깊이를 더한다. w는 최대 너비다.
        if not root:
            return 0
        level = 0
        q = deque([root])
        while q:
            for i in range(len(q)):
                node = q.popleft()
                if node.left:
                    q.append(node.left)
                if node.right:
                    q.append(node.right)
            level += 1
        return level
```

#### 풀이 3. 스택을 이용한 반복 DFS

노드와 깊이를 함께 스택에 넣고 최대 깊이를 추적한다. h는 트리 높이다.

시간 **O(n)** · 추가 공간 **O(h)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13019-L13030)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def maxDepth(self, root: TreeNode) -> int:
        # 노드와 깊이를 함께 스택에 넣고 최대 깊이를 추적한다. h는 트리 높이다.
        if not root:
            return 0
        stack = [(root, 1)]
        res = 1
        while stack:
            node, depth = stack.pop()
            if node:
                res = max(res, depth)
                stack.append((node.left, depth + 1))
                stack.append((node.right, depth + 1)) # 그냥 널이든 아니든 넣어놓고 if 에서 걸러낸다
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 3** · 스택을 이용한 반복 DFS. 시간 **O(n)** · 추가 공간 **O(h)**.

세 풀이의 시간 복잡도는 같다. 재귀 DFS와 반복 DFS의 추가 공간은 트리 높이, BFS의 추가 공간은 최대 레벨 너비에 비례한다. 호출 스택을 쓰지 않는 반복 DFS를 옮겼다.

#### C++

```cpp
#include <algorithm>
#include <utility>
#include <vector>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    int maxDepth(TreeNode* root) {
        int best = 0;
        vector<pair<TreeNode*, int>> pending{{root, 1}};
        while (!pending.empty()) {
            auto [node, depth] = pending.back();
            pending.pop_back();
            if (node) {
                best = max(best, depth);
                pending.push_back({node->left, depth + 1});
                pending.push_back({node->right, depth + 1});
            }
        }
        return best;
    }
};
```

#### Java

```java
import java.util.*;

// TreeNode는 채점 환경이 제공한다.
class Solution {
    private record Frame(TreeNode node, int depth) {}

    public int maxDepth(TreeNode root) {
        int best = 0;
        Deque<Frame> pending = new ArrayDeque<>();
        pending.push(new Frame(root, 1));
        while (!pending.isEmpty()) {
            Frame frame = pending.pop();
            if (frame.node() != null) {
                best = Math.max(best, frame.depth());
                pending.push(new Frame(frame.node().left, frame.depth() + 1));
                pending.push(new Frame(frame.node().right, frame.depth() + 1));
            }
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 22. Validate Binary Search Tree (LeetCode 98)

**난이도** 중 (Medium) · **유형** 이진 탐색 트리 · DFS

### 문제

주어진 이진 트리가 BST인지 판별한다. 각 노드의 왼쪽 서브트리에는 해당 노드보다 작은 값만, 오른쪽에는 큰 값만 있어야 한다.

**제약 조건** 중복 값이 있으면 유효한 BST가 아니다. 값은 32비트 부호 있는 정수 범위다. 노드 1~10⁴개.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4146-L4224) · [LeetCode 문제](https://leetcode.com/problems/validate-binary-search-tree/)

### 예시

**예시 1**

```text
입력
root = [2,1,3]

반환값
true
```

**예시 2**

```text
입력
root = [5,1,4,null,null,3,6]

반환값
false
```

### Python 보일러플레이트

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def isValidBST(self, root: TreeNode) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

자식으로 내려갈 때 허용 최솟값 또는 최댓값을 좁혀 전체 조상의 조건을 검사한다.

분기문의 콜론을 보완하고 편향 트리도 처리하도록 Python 재귀 한도를 확보했다.

#### 풀이 1. 조상이 정한 값의 범위 검사

시간 **O(n)** · 추가 공간 **O(h), h는 트리 높이**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4182-L4189)

```python
from sys import getrecursionlimit, setrecursionlimit


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def isValidBST(self, root: TreeNode) -> bool:
        # 자식으로 내려갈 때 허용 최솟값 또는 최댓값을 좁혀 전체 조상의 조건을 검사한다.
        setrecursionlimit(max(getrecursionlimit(), 10_128))
        def valid(node, left, right):
            if not node:
                return True
            if not (node.val < right and node.val > left):
                return False
            return valid(node.left, left, node.val) and valid(node.right, node.val, right)
        return valid(root, float("-inf"), float("inf"))
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 조상이 정한 값의 범위 검사. 시간 **O(n)** · 추가 공간 **O(h), h는 트리 높이**.

Python 풀이의 값 범위 검사를 그대로 적용하고, C++과 Java에서는 깊은 트리에서도 호출 스택이 커지지 않도록 명시적인 스택을 사용했다.

#### C++

```cpp
#include <climits>
#include <vector>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    bool isValidBST(TreeNode* root) {
        struct Bounds {
            TreeNode* node;
            long long lower;
            long long upper;
        };
        vector<Bounds> pending{{root, LLONG_MIN, LLONG_MAX}};
        while (!pending.empty()) {
            auto [node, lower, upper] = pending.back();
            pending.pop_back();
            if (!node) {
                continue;
            }
            if (node->val <= lower || node->val >= upper) {
                return false;
            }
            pending.push_back({node->left, lower, node->val});
            pending.push_back({node->right, node->val, upper});
        }
        return true;
    }
};
```

#### Java

```java
import java.util.*;

// TreeNode는 채점 환경이 제공한다.
class Solution {
    private record Bounds(TreeNode node, long lower, long upper) {}

    public boolean isValidBST(TreeNode root) {
        Deque<Bounds> pending = new ArrayDeque<>();
        pending.push(new Bounds(root, Long.MIN_VALUE, Long.MAX_VALUE));
        while (!pending.isEmpty()) {
            Bounds current = pending.pop();
            TreeNode node = current.node();
            if (node == null) {
                continue;
            }
            if (node.val <= current.lower() || node.val >= current.upper()) {
                return false;
            }
            pending.push(new Bounds(node.left, current.lower(), node.val));
            pending.push(new Bounds(node.right, node.val, current.upper()));
        }
        return true;
    }
}
```

[목차로 돌아가기](#목차)

## 23. Invert Binary Tree (LeetCode 226)

**난이도** 하 (Easy) · **유형** 이진 트리 · DFS

### 문제

이진 트리의 각 노드에서 왼쪽과 오른쪽 자식을 맞바꾼 뒤 루트 노드를 반환한다.

**제약 조건** 빈 트리가 주어질 수 있다. 노드 0~100개, −100 ≤ Node.val ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5049-L5119) · [LeetCode 문제](https://leetcode.com/problems/invert-binary-tree/)

### 예시

**예시 1**

```text
입력
root = [4,2,7,1,3,6,9]

반환값
[4,7,2,9,6,3,1]
```

**예시 2**

```text
입력
root = [2,1,3]

반환값
[2,3,1]
```

**예시 3**

```text
입력
root = []

반환값
[]
```

### Python 보일러플레이트

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def invertTree(self, root: TreeNode) -> TreeNode:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 노드의 두 자식을 교환하고 두 서브트리에도 같은 연산을 적용한다.

#### 풀이 1. 자식 교환 후 재귀

시간 **O(n)** · 추가 공간 **O(h), h는 트리 높이**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5080-L5090)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def invertTree(self, root: TreeNode) -> TreeNode:
        # 현재 노드의 두 자식을 교환하고 두 서브트리에도 같은 연산을 적용한다.
        if not root:
            return None
        # swap the children
        tmp = root.left
        root.left = root.right
        root.right = tmp

        self.invertTree(root.left)
        self.invertTree(root.right)
        return root
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 자식 교환 후 재귀. 시간 **O(n)** · 추가 공간 **O(h), h는 트리 높이**.

#### C++

```cpp
#include <algorithm>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    TreeNode* invertTree(TreeNode* root) {
        if (!root) {
            return nullptr;
        }
        swap(root->left, root->right);
        invertTree(root->left);
        invertTree(root->right);
        return root;
    }
};
```

#### Java

```java
// TreeNode는 채점 환경이 제공한다.
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }
        TreeNode left = root.left;
        root.left = root.right;
        root.right = left;
        invertTree(root.left);
        invertTree(root.right);
        return root;
    }
}
```

[목차로 돌아가기](#목차)

## 24. Linked List Cycle (LeetCode 141)

**난이도** 하 (Easy) · **유형** 연결 리스트 · 두 포인터

### 문제

단일 연결 리스트에서 next를 계속 따라갔을 때 이미 방문한 노드에 다시 도달하는지 판별한다.

**제약 조건** 예시의 pos는 꼬리가 연결되는 인덱스이며 −1은 연결이 없음을 뜻한다. 함수는 head만 받는다. 노드 0~10⁴개, −10⁵ ≤ Node.val ≤ 10⁵.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13640-L13719) · [LeetCode 문제](https://leetcode.com/problems/linked-list-cycle/)

### 예시

**예시 1**

```text
입력
head = [3,2,0,-4], pos = 1

반환값
true
```

**예시 2**

```text
입력
head = [1,2], pos = 0

반환값
true
```

**예시 3**

```text
입력
head = [1], pos = -1

반환값
false
```

pos는 예시에서 순환 연결을 나타내는 값이다. 함수 입력은 head 하나다.

### Python 보일러플레이트

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def hasCycle(self, head: ListNode) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

한 칸씩 움직이는 포인터와 두 칸씩 움직이는 포인터가 만나면 사이클이다.

값이 같은 별개 노드도 구분할 수 있게 두 포인터의 객체 동일성을 비교했다.

#### 풀이 1. 플로이드의 느린·빠른 포인터

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13695-L13702)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def hasCycle(self, head: ListNode) -> bool:
        # 한 칸씩 움직이는 포인터와 두 칸씩 움직이는 포인터가 만나면 사이클이다.
        slow,fast = head,head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                return True
        return False
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 플로이드의 느린·빠른 포인터. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
// ListNode는 채점 환경이 제공한다.
class Solution {
public:
    bool hasCycle(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head;
        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;
            if (slow == fast) {
                return true;
            }
        }
        return false;
    }
};
```

#### Java

```java
// ListNode는 채점 환경이 제공한다.
class Solution {
    public boolean hasCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {
                return true;
            }
        }
        return false;
    }
}
```

[목차로 돌아가기](#목차)

## 25. Remove Nth Node From End of List (LeetCode 19)

**난이도** 중 (Medium) · **유형** 연결 리스트 · 두 포인터

### 문제

단일 연결 리스트에서 뒤에서 n번째 노드를 제거한 뒤 머리 노드를 반환한다.

**제약 조건** 리스트에 노드가 하나 이상 있고 1 ≤ n ≤ 노드 수다. 노드 1~30개, 0 ≤ Node.val ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3250-L3322) · [LeetCode 문제](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)

### 예시

**예시 1**

```text
입력
head = [1,2,3,4,5], n = 2

반환값
[1,2,3,5]
```

**예시 2**

```text
입력
head = [1], n = 1

반환값
[]
```

**예시 3**

```text
입력
head = [1,2], n = 1

반환값
[1]
```

### Python 보일러플레이트

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def removeNthFromEnd(self, head: ListNode, n: int) -> ListNode:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

먼저 오른쪽 포인터를 n칸 이동한다. 함께 끝까지 옮기면 왼쪽 포인터의 다음 노드가 제거 대상이다.

#### 풀이 1. 더미 머리와 간격 유지

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3289-L3303)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def removeNthFromEnd(self, head: ListNode, n: int) -> ListNode:
        # 먼저 오른쪽 포인터를 n칸 이동한다. 함께 끝까지 옮기면 왼쪽 포인터의 다음 노드가 제거 대상이다.
        dummy = ListNode(0, head)
        l = dummy
        r = head
        # 거리 벌리기
        while n > 0 and r:
            r = r.next
            n -= 1
        # 끝까지 움직이기
        while r:
            l = l.next
            r = r.next
        # delete
        l.next = l.next.next
        return dummy.next
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 더미 머리와 간격 유지. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
// ListNode는 채점 환경이 제공한다.
class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) {
        ListNode dummy(0, head);
        ListNode* left = &dummy;
        ListNode* right = head;
        for (int i = 0; i < n; ++i) {
            right = right->next;
        }
        while (right) {
            left = left->next;
            right = right->next;
        }
        left->next = left->next->next;
        return dummy.next;
    }
};
```

#### Java

```java
// ListNode는 채점 환경이 제공한다.
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0, head);
        ListNode left = dummy;
        ListNode right = head;
        for (int i = 0; i < n; i++) {
            right = right.next;
        }
        while (right != null) {
            left = left.next;
            right = right.next;
        }
        left.next = left.next.next;
        return dummy.next;
    }
}
```

[목차로 돌아가기](#목차)

## 26. Min Stack (LeetCode 155)

**난이도** 중 (Medium) · **유형** 자료구조 설계 · 스택

### 문제

push(val), pop(), top(), getMin()을 지원하는 MinStack을 구현한다. getMin()은 현재 스택의 최솟값을 반환한다.

**제약 조건** 모든 연산은 O(1)이어야 한다. pop, top, getMin은 스택이 비어 있지 않을 때 호출된다. −2³¹ ≤ val ≤ 2³¹ − 1. 연산 호출은 최대 3 × 10⁴회다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L323-L433) · [LeetCode 문제](https://leetcode.com/problems/min-stack/)

### 예시

**예시 1**

```text
입력
["MinStack","push","push","push","getMin","pop","top","getMin"]
[[],[-2],[0],[-3],[],[],[],[]]

반환값
[null,null,null,null,-3,null,0,-2]
```

생성자와 push·pop 연산의 출력은 null이다.

### Python 보일러플레이트

```python
class MinStack:
    def __init__(self):
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def push(self, val: int) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def pop(self) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def top(self) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def getMin(self) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

값을 넣을 때 현재까지의 최솟값도 같은 깊이에 기록한다. 꺼낼 때 두 기록을 함께 제거한다.

push의 min 호출에서 빠진 닫는 괄호를 추가했다.

#### 풀이 1. 값 스택과 최솟값 스택

시간 **연산당 O(1), push 상각 포함** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L403-L422)

```python
class MinStack:

    def __init__(self):
        self.stack = []
        self.minStack = []

    def push(self, val: int) -> None:
        # 각 깊이마다 그 시점의 최솟값을 함께 보관한다.
        self.stack.append(val)
        val = min(val, self.minStack[-1] if self.minStack else val)
        self.minStack.append(val)

    def pop(self) -> None:
        self.stack.pop()
        self.minStack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.minStack[-1]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 값 스택과 최솟값 스택. 시간 **연산당 O(1), push 상각 포함** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class MinStack {
private:
    vector<int> values;
    vector<int> minimums;

public:
    MinStack() = default;

    void push(int val) {
        values.push_back(val);
        minimums.push_back(minimums.empty() ? val : min(val, minimums.back()));
    }

    void pop() {
        values.pop_back();
        minimums.pop_back();
    }

    int top() {
        return values.back();
    }

    int getMin() {
        return minimums.back();
    }
};
```

#### Java

```java
import java.util.*;

class MinStack {
    private final Deque<Integer> values = new ArrayDeque<>();
    private final Deque<Integer> minimums = new ArrayDeque<>();

    public MinStack() {}

    public void push(int val) {
        values.push(val);
        minimums.push(minimums.isEmpty() ? val : Math.min(val, minimums.peek()));
    }

    public void pop() {
        values.pop();
        minimums.pop();
    }

    public int top() {
        return values.peek();
    }

    public int getMin() {
        return minimums.peek();
    }
}
```

[목차로 돌아가기](#목차)

## 27. Daily Temperatures (LeetCode 739)

**난이도** 중 (Medium) · **유형** 배열 · 단조 스택

### 문제

일별 기온 배열에서 각 날 이후 처음으로 더 따뜻해지는 날까지 며칠을 기다려야 하는지 반환한다. 그런 날이 없으면 0을 넣는다.

**제약 조건** 같은 기온은 더 따뜻한 날로 세지 않는다. 1 ≤ temperatures.length ≤ 10⁵, 30 ≤ temperatures[i] ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13720-L13800) · [LeetCode 문제](https://leetcode.com/problems/daily-temperatures/)

### 예시

**예시 1**

```text
입력
temperatures = [73,74,75,71,69,72,76,73]

반환값
[1,1,4,2,1,1,0,0]
```

**예시 2**

```text
입력
temperatures = [30,40,50,60]

반환값
[1,1,1,0]
```

**예시 3**

```text
입력
temperatures = [30,60,90]

반환값
[1,1,0]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def dailyTemperatures(self, temperatures: List[int]) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

오늘 기온이 스택 꼭대기의 날보다 높을 동안 그 날의 대기 일수를 확정한다.

Python 리스트의 추가 연산을 append로 고쳤다.

#### 풀이 1. 아직 답이 없는 날의 단조 스택

시간 **O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13782-L13791)

```python
from typing import List


class Solution:
    def dailyTemperatures(self, temperatures: List[int]) -> List[int]:
        # 오늘 기온이 스택 꼭대기의 날보다 높을 동안 그 날의 대기 일수를 확정한다.
        res = [0]*len(temperatures)
        stack = [] # pair: [temp,index]

        for i,t in enumerate(temperatures):
            while stack and t>stack[-1][0]:
                stackT,stackI = stack.pop()
                res[stackI] = (i-stackI) # 여기까지 걸린 날짜
            stack.append([t,i])
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 아직 답이 없는 날의 단조 스택. 시간 **O(n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    vector<int> dailyTemperatures(vector<int>& temperatures) {
        int n = static_cast<int>(temperatures.size());
        vector<int> result(n);
        vector<int> pending;
        for (int day = 0; day < n; ++day) {
            while (!pending.empty() && temperatures[pending.back()] < temperatures[day]) {
                int previous = pending.back();
                pending.pop_back();
                result[previous] = day - previous;
            }
            pending.push_back(day);
        }
        return result;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int[] result = new int[temperatures.length];
        Deque<Integer> pending = new ArrayDeque<>();
        for (int day = 0; day < temperatures.length; day++) {
            while (!pending.isEmpty() && temperatures[pending.peek()] < temperatures[day]) {
                int previous = pending.pop();
                result[previous] = day - previous;
            }
            pending.push(day);
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 28. Container With Most Water (LeetCode 11)

**난이도** 중 (Medium) · **유형** 배열 · 두 포인터

### 문제

height[i] 길이의 수직선 중 두 개를 골라 가둘 수 있는 최대 물의 양을 반환한다. 면적은 두 선 사이 거리와 더 낮은 선의 높이를 곱한 값이다.

**제약 조건** 수직선은 두 개 이상이며 기울일 수 없다. 2 ≤ height.length ≤ 10⁵, 0 ≤ height[i] ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1297-L1382) · [LeetCode 문제](https://leetcode.com/problems/container-with-most-water/)

### 예시

**예시 1**

```text
입력
height = [1,8,6,2,5,4,8,3,7]

반환값
49
```

**예시 2**

```text
입력
height = [1,1]

반환값
1
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def maxArea(self, height: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 면적을 확인한 뒤 더 낮은 선을 안쪽으로 옮긴다. 낮은 선이 그대로면 너비가 줄 때 더 큰 면적을 만들 수 없다.

풀이 2의 while과 else 문에 누락된 콜론을 추가했다.

#### 풀이 1. 모든 선 쌍 비교

모든 왼쪽·오른쪽 인덱스 쌍의 면적을 계산한다.

시간 **O(n²)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1336-L1342)

```python
from typing import List


class Solution:
    def maxArea(self, height: List[int]) -> int:
        # 모든 왼쪽·오른쪽 인덱스 쌍의 면적을 계산한다.
        res = 0
        for l in range(len(height)):
            for r in range(l+1, len(height)):
                area = (r-l)*min(height[l],height[r])
                res = max(res, area)
        return res
```

#### 풀이 2. 양끝에서 낮은 선 이동

두 끝의 면적을 계산하고 낮은 선만 움직인다.

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1350-L1361)

```python
from typing import List


class Solution:
    def maxArea(self, height: List[int]) -> int:
        # 두 끝의 면적을 계산하고 낮은 선만 움직인다.
        res = 0
        l,r = 0,len(height)-1

        while l < r:
            area = (r-l)*min(height[l],height[r])
            res = max(res, area)
            if height[l] < height[r]:
                l += 1
            else:
                r -= 1
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 양끝에서 낮은 선 이동. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    int maxArea(vector<int>& height) {
        int best = 0;
        int left = 0;
        int right = static_cast<int>(height.size()) - 1;
        while (left < right) {
            best = max(best, (right - left) * min(height[left], height[right]));
            if (height[left] < height[right]) {
                ++left;
            } else {
                --right;
            }
        }
        return best;
    }
};
```

#### Java

```java
class Solution {
    public int maxArea(int[] height) {
        int best = 0;
        int left = 0;
        int right = height.length - 1;
        while (left < right) {
            best = Math.max(best, (right - left) * Math.min(height[left], height[right]));
            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 29. Subarray Sum Equals K (LeetCode 560)

**난이도** 중 (Medium) · **유형** 배열 · 누적 합 · 해시맵

### 문제

정수 배열 nums에서 합이 k인 비어 있지 않은 연속 부분 배열의 개수를 반환한다.

**제약 조건** 음수와 0을 포함할 수 있다. 1 ≤ nums.length ≤ 2 × 10⁴, −1,000 ≤ nums[i] ≤ 1,000, −10⁷ ≤ k ≤ 10⁷.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13457-L13545) · [LeetCode 문제](https://leetcode.com/problems/subarray-sum-equals-k/)

### 예시

**예시 1**

```text
입력
nums = [1,1,1], k = 2

반환값
2
```

**예시 2**

```text
입력
nums = [1,2,3], k = 3

반환값
2
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 누적 합에서 k를 뺀 값이 이전에 등장한 횟수를 더한다. 배열 시작을 포함하도록 합 0을 1회 등록한다.

누적 합에 붙은 불필요한 기호를 제거하고 빈도표 변수명을 통일했다.

#### 풀이 1. 누적 합 빈도표

시간 **평균 O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13506-L13518)

```python
from typing import List


class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        # 현재 누적 합에서 k를 뺀 값이 이전에 등장한 횟수를 더한다. 배열 시작을 포함하도록 합 0을 1회 등록한다.
        res = 0
        curSum = 0
        prefixSums = {0:1}

        for n in nums:
            curSum += n
            diff = curSum - k
            # 이미 있었나 더해봄
            res += prefixSums.get(diff,0)
            # 해시맵 갱신
            prefixSums[curSum] = 1+prefixSums.get(curSum,0)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 누적 합 빈도표. 시간 **평균 O(n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <unordered_map>
#include <vector>

using namespace std;

class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> frequencies{{0, 1}};
        int count = 0;
        int prefix = 0;
        for (int value : nums) {
            prefix += value;
            auto found = frequencies.find(prefix - k);
            if (found != frequencies.end()) {
                count += found->second;
            }
            ++frequencies[prefix];
        }
        return count;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> frequencies = new HashMap<>();
        frequencies.put(0, 1);
        int count = 0;
        int prefix = 0;
        for (int value : nums) {
            prefix += value;
            count += frequencies.getOrDefault(prefix - k, 0);
            frequencies.merge(prefix, 1, Integer::sum);
        }
        return count;
    }
}
```

[목차로 돌아가기](#목차)

## 30. Coin Change (LeetCode 322)

**난이도** 중 (Medium) · **유형** 동적 계획법 · 무한 배낭

### 문제

동전 단위 coins를 각각 원하는 만큼 써서 amount를 만드는 데 필요한 최소 동전 개수를 반환한다. 만들 수 없으면 −1을 반환한다.

**제약 조건** 동전 단위는 양수이며 amount는 0 이상이다. 1 ≤ coins.length ≤ 12, 1 ≤ coins[i] ≤ 2³¹ − 1, 0 ≤ amount ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4038-L4145) · [LeetCode 문제](https://leetcode.com/problems/coin-change/)

### 예시

**예시 1**

```text
입력
coins = [1,2,5], amount = 11

반환값
3
```

**예시 2**

```text
입력
coins = [2], amount = 3

반환값
-1
```

**예시 3**

```text
입력
coins = [1], amount = 0

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

금액 0의 답을 0으로 두고, 각 금액에서 마지막 동전 하나를 뺀 상태로부터 답을 갱신한다.

#### 풀이 1. 금액별 최소 개수 DP

시간 **O(Ac), A는 목표 금액, c는 동전 종류 수** · 추가 공간 **O(A)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4087-L4094)

```python
from typing import List


class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        # 금액 0의 답을 0으로 두고, 각 금액에서 마지막 동전 하나를 뺀 상태로부터 답을 갱신한다.
        dp = [amount+1] * (amount+1)
        dp[0] = 0 # base case
        for a in range(1, amount+1):
            for c in coins:
                if a -c >= 0:
                    dp[a] = min(dp[a], 1+dp[a-c])
        return dp[amount] if dp[amount] != amount + 1 else -1
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 금액별 최소 개수 DP. 시간 **O(Ac), A는 목표 금액, c는 동전 종류 수** · 추가 공간 **O(A)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        vector<int> dp(amount + 1, amount + 1);
        dp[0] = 0;
        for (int value = 1; value <= amount; ++value) {
            for (int coin : coins) {
                if (coin <= value) {
                    dp[value] = min(dp[value], 1 + dp[value - coin]);
                }
            }
        }
        return dp[amount] == amount + 1 ? -1 : dp[amount];
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int coinChange(int[] coins, int amount) {
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, amount + 1);
        dp[0] = 0;
        for (int value = 1; value <= amount; value++) {
            for (int coin : coins) {
                if (coin <= value) {
                    dp[value] = Math.min(dp[value], 1 + dp[value - coin]);
                }
            }
        }
        return dp[amount] == amount + 1 ? -1 : dp[amount];
    }
}
```

[목차로 돌아가기](#목차)

## 31. Climbing Stairs (LeetCode 70)

**난이도** 하 (Easy) · **유형** 동적 계획법 · 점화식

### 문제

한 번에 한 칸 또는 두 칸씩 올라 n번째 계단에 도달하는 서로 다른 방법의 수를 반환한다.

**제약 조건** 1 ≤ n ≤ 45.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12347-L12409) · [LeetCode 문제](https://leetcode.com/problems/climbing-stairs/)

### 예시

**예시 1**

```text
입력
n = 2

반환값
2
```

**예시 2**

```text
입력
n = 3

반환값
3
```

### Python 보일러플레이트

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

마지막 이동이 한 칸인 경우와 두 칸인 경우의 수를 더한다. 두 상태를 갱신하며 진행한다.

#### 풀이 1. 직전 두 상태만 유지

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12394-L12400)

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        # 마지막 이동이 한 칸인 경우와 두 칸인 경우의 수를 더한다. 두 상태를 갱신하며 진행한다.
        one,two=1,1
        for i in range(n-1):
            temp = one
            one = one+two
            two = temp
        return one
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 직전 두 상태만 유지. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
class Solution {
public:
    int climbStairs(int n) {
        int one = 1;
        int two = 1;
        for (int i = 1; i < n; ++i) {
            int previous = one;
            one += two;
            two = previous;
        }
        return one;
    }
};
```

#### Java

```java
class Solution {
    public int climbStairs(int n) {
        int one = 1;
        int two = 1;
        for (int i = 1; i < n; i++) {
            int previous = one;
            one += two;
            two = previous;
        }
        return one;
    }
}
```

[목차로 돌아가기](#목차)

## 32. Unique Paths (LeetCode 62)

**난이도** 중 (Medium) · **유형** 격자 · 동적 계획법

### 문제

m행 n열 격자의 왼쪽 위에서 오른쪽 아래로 가는 경로의 수를 반환한다. 매번 오른쪽 또는 아래로 한 칸 이동할 수 있다.

**제약 조건** 1 ≤ m, n ≤ 100. 답은 2 × 10⁹ 이하로 주어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5252-L5314) · [LeetCode 문제](https://leetcode.com/problems/unique-paths/)

### 예시

**예시 1**

```text
입력
m = 3, n = 7

반환값
28
```

**예시 2**

```text
입력
m = 3, n = 2

반환값
3
```

### Python 보일러플레이트

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

아래 행을 보관하고, 현재 행을 오른쪽부터 계산한다.

새 행의 변수명을 통일했다.

#### 풀이 1. 오른쪽과 아래쪽 경로를 더하는 행 DP

시간 **O(mn)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5297-L5305)

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        # 아래 행을 보관하고, 현재 행을 오른쪽부터 계산한다.
        row = [1] *n

        for i in range(m-1):
            newRow = [1] *n
            for j in range(n-2,-1,-1):
                newRow[j] = newRow[j+1]+row[j]
            row = newRow
        return row[0]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 오른쪽과 아래쪽 경로를 더하는 행 DP. 시간 **O(mn)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    int uniquePaths(int m, int n) {
        vector<int> below(n, 1);
        for (int i = 1; i < m; ++i) {
            vector<int> row(n, 1);
            for (int j = n - 2; j >= 0; --j) {
                row[j] = row[j + 1] + below[j];
            }
            below.swap(row);
        }
        return below[0];
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int uniquePaths(int m, int n) {
        int[] below = new int[n];
        Arrays.fill(below, 1);
        for (int i = 1; i < m; i++) {
            int[] row = new int[n];
            row[n - 1] = 1;
            for (int j = n - 2; j >= 0; j--) {
                row[j] = row[j + 1] + below[j];
            }
            below = row;
        }
        return below[0];
    }
}
```

[목차로 돌아가기](#목차)

## 33. Longest Increasing Subsequence (LeetCode 300)

**난이도** 중 (Medium) · **유형** 배열 · 동적 계획법

### 문제

정수 배열 nums에서 엄격하게 증가하는 가장 긴 부분 수열의 길이를 구한다. 남긴 원소의 순서는 유지하며 서로 붙어 있을 필요는 없다.

**제약 조건** 배열은 비어 있지 않으며 같거나 작은 값은 증가로 인정하지 않는다. 1 ≤ nums.length ≤ 2,500, −10⁴ ≤ nums[i] ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4225-L4324) · [LeetCode 문제](https://leetcode.com/problems/longest-increasing-subsequence/)

### 예시

**예시 1**

```text
입력
nums = [10,9,2,5,3,7,101,18]

반환값
4
```

**예시 2**

```text
입력
nums = [0,1,0,3,2,3]

반환값
4
```

**예시 3**

```text
입력
nums = [7,7,7,7,7,7,7]

반환값
1
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

오른쪽부터 각 위치를 시작으로 하는 최장 길이를 기록하고, 더 큰 뒤쪽 값에 이어 붙인다.

#### 풀이 1. 시작 위치별 LIS DP

시간 **O(n²)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4276-L4284)

```python
from typing import List


class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        # 오른쪽부터 각 위치를 시작으로 하는 최장 길이를 기록하고, 더 큰 뒤쪽 값에 이어 붙인다.
        LIS = [1] * len(nums)
        # 거꾸로 루프돈다 여기선
        for i in range(len(nums)-1, -1, -1):
            for j in range(i+1, len(nums)):
                # 앞에꺼보다 커야 LIS 가 증가할 수 있음
                if nums[i] < nums[j]:
                    LIS[i] = max(LIS[i], 1+LIS[j])
        return max(LIS)
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 시작 위치별 LIS DP. 시간 **O(n²)** · 추가 공간 **O(n)**.

위키의 실행 코드 중 선택한 구현은 O(n²) DP다. O(n log n)은 원문 문제의 추가 도전으로 제시된다.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        vector<int> length(n, 1);
        int best = 1;
        for (int i = n - 1; i >= 0; --i) {
            for (int j = i + 1; j < n; ++j) {
                if (nums[i] < nums[j]) {
                    length[i] = max(length[i], 1 + length[j]);
                }
            }
            best = max(best, length[i]);
        }
        return best;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int lengthOfLIS(int[] nums) {
        int[] length = new int[nums.length];
        Arrays.fill(length, 1);
        int best = 1;
        for (int i = nums.length - 1; i >= 0; i--) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] < nums[j]) {
                    length[i] = Math.max(length[i], 1 + length[j]);
                }
            }
            best = Math.max(best, length[i]);
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 34. Subsets (LeetCode 78)

**난이도** 중 (Medium) · **유형** 배열 · 백트래킹

### 문제

서로 다른 정수 배열 nums의 모든 부분집합을 반환한다. 빈 집합도 포함한다.

**제약 조건** 원소가 모두 서로 다르며 결과의 순서는 자유다. 1 ≤ nums.length ≤ 10, −10 ≤ nums[i] ≤ 10.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4974-L5048) · [LeetCode 문제](https://leetcode.com/problems/subsets/)

### 예시

**예시 1**

```text
입력
nums = [1,2,3]

반환값
[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
```

**예시 2**

```text
입력
nums = [0]

반환값
[[],[0]]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

각 원소를 포함하는 분기와 제외하는 분기를 탐색하고 리프에서 부분집합을 복사한다.

#### 풀이 1. 포함하거나 건너뛰는 DFS

시간 **O(n·2ⁿ)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5007-L5021)

```python
from typing import List


class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        # 각 원소를 포함하는 분기와 제외하는 분기를 탐색하고 리프에서 부분집합을 복사한다.
        res = []
        subset = []
        def dfs(i):
            if i >= len(nums):
                res.append(subset.copy())
                return
            # decision to include nums[i]
            subset.append(nums[i])
            dfs(i+1)
            # decision NOT to include nums[i]
            subset.pop()
            dfs(i+1)
        dfs(0)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 포함하거나 건너뛰는 DFS. 시간 **O(n·2ⁿ)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    vector<vector<int>> subsets(vector<int>& nums) {
        vector<vector<int>> result;
        vector<int> current;
        collect(nums, 0, current, result);
        return result;
    }

private:
    void collect(const vector<int>& nums, int i, vector<int>& current, vector<vector<int>>& result) {
        if (i == static_cast<int>(nums.size())) {
            result.push_back(current);
            return;
        }
        current.push_back(nums[i]);
        collect(nums, i + 1, current, result);
        current.pop_back();
        collect(nums, i + 1, current, result);
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        collect(nums, 0, new ArrayList<>(), result);
        return result;
    }

    private void collect(int[] nums, int i, List<Integer> current, List<List<Integer>> result) {
        if (i == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        current.add(nums[i]);
        collect(nums, i + 1, current, result);
        current.remove(current.size() - 1);
        collect(nums, i + 1, current, result);
    }
}
```

[목차로 돌아가기](#목차)

## 35. Permutations (LeetCode 46)

**난이도** 중 (Medium) · **유형** 배열 · 백트래킹

### 문제

서로 다른 정수 배열 nums의 모든 순열을 반환한다.

**제약 조건** 원소가 하나 이상이며 결과 순서는 자유다. 1 ≤ nums.length ≤ 6, −10 ≤ nums[i] ≤ 10.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2303-L2368) · [LeetCode 문제](https://leetcode.com/problems/permutations/)

### 예시

**예시 1**

```text
입력
nums = [1,2,3]

반환값
[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
```

**예시 2**

```text
입력
nums = [0,1]

반환값
[[0,1],[1,0]]
```

**예시 3**

```text
입력
nums = [1]

반환값
[[1]]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

빈 순열에서 시작해 각 값을 기존 순열의 모든 위치에 삽입하고 다음 단계의 목록으로 삼는다.

풀이 1의 기저 조건 괄호와 리스트 복사 호출을 고쳤다. 위키에 다시 등장하는 풀이 2와 3도 포함했다.

#### 풀이 1. 원소를 하나 빼고 재귀 호출

원소 하나를 빼서 남은 순열을 구하고 각 끝에 붙인다.

시간 **O(n·n!)** · 추가 공간 **O(n·n!), 중간 결과 포함**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2338-L2356)

```python
from typing import List


class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        # 원소 하나를 빼서 남은 순열을 구하고 각 끝에 붙인다.
        result = []

        #base case
        if len(nums) == 1:
            return [nums.copy()] #[nums[:]]

        for i in range(len(nums)):
            # 이번 숫자 빼고 재귀 호출
            n = nums.pop(0)
            perms = self.permute(nums)

            # 뺀걸 재귀호출 결과에 다시 붙이기
            for perm in perms:
                perm.append(n)
            result.extend(perms)
            # 다시 되돌리기
            nums.append(n)
        return result
```

#### 풀이 2. 각 위치에 삽입하는 재귀

뒤쪽 배열의 순열마다 첫 원소를 가능한 모든 위치에 삽입한다.

시간 **O(n·n!)** · 추가 공간 **O(n·n!), 중간 결과 포함**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L53472-L53484)

```python
from typing import List


class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        # 뒤쪽 배열의 순열마다 첫 원소를 가능한 모든 위치에 삽입한다.
        if len(nums) == 0:
            return [[]]

        perms = self.permute(nums[1:])
        res = []
        for p in perms:
            for i in range(len(p)+1): # 끝에도 넣을 수 있으니
                p_copy = p.copy()
                p_copy.insert(i, nums[0])
                res.append(p_copy)
        return res
```

#### 풀이 3. 각 위치에 삽입하는 반복

빈 순열에서 시작해 각 원소를 모든 위치에 넣고 다음 순열 목록으로 교체한다.

시간 **O(n·n!)** · 추가 공간 **O(n·n!), 중간 결과 포함**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L53490-L53501)

```python
from typing import List


class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        # 빈 순열에서 시작해 각 원소를 모든 위치에 넣고 다음 순열 목록으로 교체한다.
        perms = [[]]
        for n in nums:
            new_perms = []
            for p in perms:
                for i in range(len(p)+1):
                    p_copy = p.copy()
                    p_copy.insert(i,n)
                    new_perms.append(p_copy)
            perms = new_perms
        return perms
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 3** · 각 위치에 삽입하는 반복. 시간 **O(n·n!)** · 추가 공간 **O(n·n!), 중간 결과 포함**.

세 풀이 모두 출력 크기와 같은 차수로 순열을 만든다. 반복형 풀이 3을 옮겼다.

#### C++

```cpp
#include <algorithm>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    vector<vector<int>> permute(vector<int>& nums) {
        vector<vector<int>> permutations(1);
        for (int value : nums) {
            vector<vector<int>> next;
            for (const auto& permutation : permutations) {
                for (int i = 0; i <= static_cast<int>(permutation.size()); ++i) {
                    auto copy = permutation;
                    copy.insert(copy.begin() + i, value);
                    next.push_back(move(copy));
                }
            }
            permutations.swap(next);
        }
        return permutations;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> permutations = new ArrayList<>();
        permutations.add(new ArrayList<>());
        for (int value : nums) {
            List<List<Integer>> next = new ArrayList<>();
            for (List<Integer> permutation : permutations) {
                for (int i = 0; i <= permutation.size(); i++) {
                    List<Integer> copy = new ArrayList<>(permutation);
                    copy.add(i, value);
                    next.add(copy);
                }
            }
            permutations = next;
        }
        return permutations;
    }
}
```

[목차로 돌아가기](#목차)

## 36. Combination Sum (LeetCode 39)

**난이도** 중 (Medium) · **유형** 백트래킹 · 조합

### 문제

서로 다른 양의 정수 후보를 이용해 합이 target인 모든 고유 조합을 반환한다. 한 후보를 여러 번 사용할 수 있다.

**제약 조건** 후보는 양수이며 결과의 순서는 자유다. 1 ≤ candidates.length ≤ 30, 1 ≤ candidates[i] ≤ 200, 1 ≤ target ≤ 500.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12042-L12139) · [LeetCode 문제](https://leetcode.com/problems/combination-sum/)

### 예시

**예시 1**

```text
입력
candidates = [2,3,6,7], target = 7

반환값
[[2,2,3],[7]]
```

**예시 2**

```text
입력
candidates = [2,3,5], target = 8

반환값
[[2,2,2,2],[2,3,3],[3,5]]
```

**예시 3**

```text
입력
candidates = [2], target = 1

반환값
[]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

포함하는 가지에서는 같은 인덱스로 재귀 호출하고, 제외하는 가지에서 다음 인덱스로 이동한다.

#### 풀이 1. 같은 후보를 유지하거나 다음 후보로 이동

시간 **O(S + L), S는 탐색 상태 수, L은 결과에 담긴 원소 총수** · 추가 공간 **O(c + d), c는 후보 수, d는 최대 조합 길이**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12095-L12110)

```python
from typing import List


class Solution:
    def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:
        # 포함하는 가지에서는 같은 인덱스로 재귀 호출하고, 제외하는 가지에서 다음 인덱스로 이동한다.
        res=[]
        def dfs(i,cur,total):
            if total == target:
                res.append(cur.copy())
                return
            if i >= len(candidates) or total > target:
                return
            # 포함시키기
            cur.append(candidates[i])
            dfs(i,cur,total+candidates[i])
            # 포함하지 않기
            cur.pop()
            dfs(i+1,cur,total)
        dfs(0,[],0)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 같은 후보를 유지하거나 다음 후보로 이동. 시간 **O(S + L), S는 탐색 상태 수, L은 결과에 담긴 원소 총수** · 추가 공간 **O(c + d), c는 후보 수, d는 최대 조합 길이**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
        vector<vector<int>> result;
        vector<int> current;
        collect(candidates, target, 0, current, result);
        return result;
    }

private:
    void collect(const vector<int>& candidates, int remaining, int i,
                 vector<int>& current, vector<vector<int>>& result) {
        if (remaining == 0) {
            result.push_back(current);
            return;
        }
        if (remaining < 0 || i == static_cast<int>(candidates.size())) {
            return;
        }
        current.push_back(candidates[i]);
        collect(candidates, remaining - candidates[i], i, current, result);
        current.pop_back();
        collect(candidates, remaining, i + 1, current, result);
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        collect(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }

    private void collect(int[] candidates, int remaining, int i,
                         List<Integer> current, List<List<Integer>> result) {
        if (remaining == 0) {
            result.add(new ArrayList<>(current));
            return;
        }
        if (remaining < 0 || i == candidates.length) {
            return;
        }
        current.add(candidates[i]);
        collect(candidates, remaining - candidates[i], i, current, result);
        current.remove(current.size() - 1);
        collect(candidates, remaining, i + 1, current, result);
    }
}
```

[목차로 돌아가기](#목차)

## 37. Generate Parentheses (LeetCode 22)

**난이도** 중 (Medium) · **유형** 문자열 · 백트래킹

### 문제

괄호 n쌍으로 만들 수 있는 모든 올바른 괄호 문자열을 반환한다.

**제약 조건** n은 양수이며 닫는 괄호는 이미 연 괄호와 짝을 이뤄야 한다. 1 ≤ n ≤ 8.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6436-L6493) · [LeetCode 문제](https://leetcode.com/problems/generate-parentheses/)

### 예시

**예시 1**

```text
입력
n = 3

반환값
["((()))","(()())","(())()","()(())","()()()"]
```

**예시 2**

```text
입력
n = 1

반환값
["()"]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def generateParenthesis(self, n: int) -> List[str]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

여는 괄호는 n개까지 추가하고, 닫는 괄호는 열려 있는 괄호가 남아 있을 때만 추가한다.

#### 풀이 1. 유효한 접두사만 만드는 DFS

시간 **O(n·Cₙ), Cₙ은 n번째 카탈란 수** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6464-L6483)

```python
from typing import List


class Solution:
    def generateParenthesis(self, n: int) -> List[str]:
        # 여는 괄호는 n개까지 추가하고, 닫는 괄호는 열려 있는 괄호가 남아 있을 때만 추가한다.
        # only add open parenthesis if open < n
        # only add a closing parenthesis if closed < open
        # valid IIF open == closed == n
        stack = []
        res = []
        def backtrack(openN, closedN):
            if openN == closedN == n:
                res.append("".join(stack)) # 결과를 스택에 추가
                return
            if openN < n:
                stack.append("(")
                backtrack(openN+1, closedN)
                stack.pop()
            if closedN < openN:
                stack.append(")")
                backtrack(openN, closedN+1)
                stack.pop()
        backtrack(0,0)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 유효한 접두사만 만드는 DFS. 시간 **O(n·Cₙ), Cₙ은 n번째 카탈란 수** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    vector<string> generateParenthesis(int n) {
        vector<string> result;
        string current;
        collect(n, 0, 0, current, result);
        return result;
    }

private:
    void collect(int n, int opened, int closed, string& current, vector<string>& result) {
        if (opened == n && closed == n) {
            result.push_back(current);
            return;
        }
        if (opened < n) {
            current.push_back('(');
            collect(n, opened + 1, closed, current, result);
            current.pop_back();
        }
        if (closed < opened) {
            current.push_back(')');
            collect(n, opened, closed + 1, current, result);
            current.pop_back();
        }
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        collect(n, 0, 0, new StringBuilder(), result);
        return result;
    }

    private void collect(int n, int opened, int closed, StringBuilder current, List<String> result) {
        if (opened == n && closed == n) {
            result.add(current.toString());
            return;
        }
        if (opened < n) {
            current.append('(');
            collect(n, opened + 1, closed, current, result);
            current.setLength(current.length() - 1);
        }
        if (closed < opened) {
            current.append(')');
            collect(n, opened, closed + 1, current, result);
            current.setLength(current.length() - 1);
        }
    }
}
```

[목차로 돌아가기](#목차)

## 38. Clone Graph (LeetCode 133)

**난이도** 중 (Medium) · **유형** 그래프 · DFS · 해시맵

### 문제

연결된 무향 그래프의 노드 하나가 주어질 때, 전체 그래프를 깊은 복사해 대응하는 노드를 반환한다.

**제약 조건** adjList는 예시의 그래프 표현이다. 실제 함수는 Node를 받으며 빈 그래프는 null이다. 노드 0~100개, 1 ≤ Node.val ≤ 100. 노드 값은 유일하며 중복 간선과 자기 루프는 없다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6026-L6185) · [LeetCode 문제](https://leetcode.com/problems/clone-graph/)

### 예시

**예시 1**

```text
입력
adjList = [[2,4],[1,3],[2,4],[1,3]]

반환값
[[2,4],[1,3],[2,4],[1,3]]
```

**예시 2**

```text
입력
adjList = [[]]

반환값
[[]]
```

**예시 3**

```text
입력
adjList = []

반환값
[]
```

그래프는 인접 목록으로 표시한다. 반환 노드는 입력 그래프와 구조가 같고 객체는 서로 독립이다.

### Python 보일러플레이트

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = [] if neighbors is None else neighbors


class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

노드를 만들자마자 매핑에 저장한 뒤 이웃을 방문한다. 이미 복제한 노드는 같은 객체를 재사용한다.

#### 풀이 1. DFS와 원본→복제 노드 매핑

시간 **평균 O(V + E)** · 추가 공간 **O(V)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6099-L6111)

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = [] if neighbors is None else neighbors


class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        # 노드를 만들자마자 매핑에 저장한 뒤 이웃을 방문한다. 이미 복제한 노드는 같은 객체를 재사용한다.
        oldToNew = {} # 해시맵
        def dfs(node):
            if node in oldToNew:
                return oldToNew[node] # 이미 만들었으면 만들어진 클론 리턴
            # 카피를 만들고 해시맵에 저장
            copy = Node(node.val)
            oldToNew[node] = copy
            for nei in node.neighbors:
                # 새로 만들어진 클론을 이번 클론의 이웃으로 추가
                copy.neighbors.append(dfs(nei))
            return copy
        return dfs(node) if node else None
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · DFS와 원본→복제 노드 매핑. 시간 **평균 O(V + E)** · 추가 공간 **O(V)**.

#### C++

```cpp
#include <unordered_map>

using namespace std;

// Node는 채점 환경이 제공한다.
class Solution {
public:
    Node* cloneGraph(Node* node) {
        unordered_map<Node*, Node*> copies;
        return node ? clone(node, copies) : nullptr;
    }

private:
    Node* clone(Node* node, unordered_map<Node*, Node*>& copies) {
        auto old = copies.find(node);
        if (old != copies.end()) {
            return old->second;
        }
        Node* copy = new Node(node->val);
        copies[node] = copy;
        for (Node* neighbor : node->neighbors) {
            copy->neighbors.push_back(clone(neighbor, copies));
        }
        return copy;
    }
};
```

#### Java

```java
import java.util.*;

// Node는 채점 환경이 제공한다.
class Solution {
    public Node cloneGraph(Node node) {
        Map<Node, Node> copies = new HashMap<>();
        return node == null ? null : clone(node, copies);
    }

    private Node clone(Node node, Map<Node, Node> copies) {
        Node old = copies.get(node);
        if (old != null) {
            return old;
        }
        Node copy = new Node(node.val);
        copies.put(node, copy);
        for (Node neighbor : node.neighbors) {
            copy.neighbors.add(clone(neighbor, copies));
        }
        return copy;
    }
}
```

[목차로 돌아가기](#목차)

## 39. Rotting Oranges (LeetCode 994)

**난이도** 중 (Medium) · **유형** 그래프 · 격자 · 다중 시작점 BFS

### 문제

격자의 0은 빈칸, 1은 신선한 오렌지, 2는 썩은 오렌지다. 매분 썩은 오렌지가 상하좌우의 신선한 오렌지를 썩게 한다. 모두 썩기까지 필요한 최소 시간을 구하고 불가능하면 −1을 반환한다.

**제약 조건** 신선한 오렌지가 처음부터 없으면 0을 반환한다. 1 ≤ m, n ≤ 10.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L21259-L21336) · [LeetCode 문제](https://leetcode.com/problems/rotting-oranges/)

### 예시

**예시 1**

```text
입력
grid = [[2,1,1],[1,1,0],[0,1,1]]

반환값
4
```

**예시 2**

```text
입력
grid = [[2,1,1],[0,1,1],[1,0,1]]

반환값
-1
```

**예시 3**

```text
입력
grid = [[0,2]]

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def orangesRotting(self, grid: List[List[int]]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

초기 썩은 칸을 큐에 모두 넣고, 큐의 한 레벨을 처리할 때마다 1분을 더한다.

메서드 이름과 열 수 변수명을 고치고 신선한 오렌지와 썩은 오렌지를 값 1과 2로 구별했다.

#### 풀이 1. 모든 썩은 오렌지에서 동시에 BFS

시간 **O(mn)** · 추가 공간 **O(mn)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L21304-L21327)

```python
from typing import List


from collections import deque


class Solution:
    def orangesRotting(self, grid: List[List[int]]) -> int:
        # 초기 썩은 칸을 큐에 모두 넣고, 큐의 한 레벨을 처리할 때마다 1분을 더한다.
        q = deque()
        time,fresh = 0,0
        ROWS,COLS = len(grid),len(grid[0])
        for r in range(ROWS):
            for c in range(COLS):
                if grid[r][c] == 1:
                    fresh += 1
                elif grid[r][c] == 2:
                    q.append([r,c])
        directions = [[0,1],[0,-1],[1,0],[-1,0]]
        while q and fresh > 0:
            for i in range(len(q)): # 이건 스냅샷이니 한번만 실행되고 큐에 원소가 추가돼도 바뀌지 않는다
                r,c = q.popleft()
                for dr,dc in directions:
                    row,col = r+dr,c+dc
                    # if in bounds and fresh, make rotten
                    if (row<0 or row==ROWS or col<0 or col==COLS or grid[row][col] != 1):
                        continue
                    grid[row][col] = 2
                    q.append([row,col])
                    fresh -= 1
            time +=1
        return time if fresh == 0 else -1
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 모든 썩은 오렌지에서 동시에 BFS. 시간 **O(mn)** · 추가 공간 **O(mn)**.

#### C++

```cpp
#include <queue>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {
        int rows = static_cast<int>(grid.size());
        int cols = static_cast<int>(grid[0].size());
        queue<pair<int, int>> pending;
        int fresh = 0;
        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                if (grid[r][c] == 1) {
                    ++fresh;
                } else if (grid[r][c] == 2) {
                    pending.push({r, c});
                }
            }
        }
        const int directions[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int minutes = 0;
        while (!pending.empty() && fresh > 0) {
            for (int remaining = static_cast<int>(pending.size()); remaining > 0; --remaining) {
                auto [r, c] = pending.front();
                pending.pop();
                for (const auto& direction : directions) {
                    int nr = r + direction[0];
                    int nc = c + direction[1];
                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;
                        pending.push({nr, nc});
                        --fresh;
                    }
                }
            }
            ++minutes;
        }
        return fresh == 0 ? minutes : -1;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int orangesRotting(int[][] grid) {
        int rows = grid.length;
        int cols = grid[0].length;
        Deque<int[]> pending = new ArrayDeque<>();
        int fresh = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1) {
                    fresh++;
                } else if (grid[r][c] == 2) {
                    pending.addLast(new int[]{r, c});
                }
            }
        }
        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int minutes = 0;
        while (!pending.isEmpty() && fresh > 0) {
            for (int remaining = pending.size(); remaining > 0; remaining--) {
                int[] cell = pending.removeFirst();
                for (int[] direction : directions) {
                    int nr = cell[0] + direction[0];
                    int nc = cell[1] + direction[1];
                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;
                        pending.addLast(new int[]{nr, nc});
                        fresh--;
                    }
                }
            }
            minutes++;
        }
        return fresh == 0 ? minutes : -1;
    }
}
```

[목차로 돌아가기](#목차)

## 40. Lowest Common Ancestor of a Binary Search Tree (LeetCode 235)

**난이도** 하 (Easy) · **유형** 이진 탐색 트리 · 탐색

### 문제

BST의 두 노드 p와 q를 모두 자손으로 갖는 가장 낮은 노드를 반환한다. 노드는 자기 자신의 자손으로 취급한다.

**제약 조건** p와 q는 트리에 존재하며 노드 값은 서로 다르다. p ≠ q. 노드 2~10⁵개, −10⁹ ≤ Node.val ≤ 10⁹.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11188-L11261) · [LeetCode 문제](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)

### 예시

**예시 1**

```text
입력
root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8

반환값
6
```

**예시 2**

```text
입력
root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4

반환값
2
```

**예시 3**

```text
입력
root = [2,1], p = 2, q = 1

반환값
2
```

p, q와 출력은 해당 노드의 값으로 표시한다.

### Python 보일러플레이트

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

두 값이 현재 값의 같은 쪽에 있으면 그쪽으로 내려간다. 서로 갈라지거나 현재 값이 대상이면 그 노드가 답이다.

#### 풀이 1. BST의 값으로 분기점 찾기

시간 **O(h), h는 트리 높이** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11232-L11241)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        # 두 값이 현재 값의 같은 쪽에 있으면 그쪽으로 내려간다. 서로 갈라지거나 현재 값이 대상이면 그 노드가 답이다.
        cur = root

        while cur:
            if p.val > cur.val and q.val > cur.val:
                cur = cur.right
            elif p.val < cur.val and q.val < cur.val:
                cur = cur.left
            else:
                return cur
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · BST의 값으로 분기점 찾기. 시간 **O(h), h는 트리 높이** · 추가 공간 **O(1)**.

#### C++

```cpp
// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
        while (root) {
            if (p->val > root->val && q->val > root->val) {
                root = root->right;
            } else if (p->val < root->val && q->val < root->val) {
                root = root->left;
            } else {
                return root;
            }
        }
        return nullptr;
    }
};
```

#### Java

```java
// TreeNode는 채점 환경이 제공한다.
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        while (root != null) {
            if (p.val > root.val && q.val > root.val) {
                root = root.right;
            } else if (p.val < root.val && q.val < root.val) {
                root = root.left;
            } else {
                return root;
            }
        }
        return null;
    }
}
```

[목차로 돌아가기](#목차)

## 41. Kth Smallest Element in a BST (LeetCode 230)

**난이도** 중 (Medium) · **유형** 이진 탐색 트리 · 중위 순회 · 스택

### 문제

BST에 들어 있는 값 중 작은 순서로 k번째 값을 반환한다. k는 1부터 센다.

**제약 조건** 1 ≤ k ≤ 노드 수. 노드는 최대 10⁴개, 0 ≤ Node.val ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6494-L6594) · [LeetCode 문제](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)

### 예시

**예시 1**

```text
입력
root = [3,1,4,null,2], k = 1

반환값
1
```

**예시 2**

```text
입력
root = [5,3,6,2,4,null,null,1], k = 3

반환값
3
```

### Python 보일러플레이트

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def kthSmallest(self, root: TreeNode, k: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

왼쪽 경로를 스택에 쌓고 노드를 꺼내며 k번째로 방문하는 값을 반환한다.

현재 노드 또는 스택 중 하나라도 남으면 중위 순회를 이어 가도록 고쳤다.

#### 풀이 1. 스택을 이용한 중위 순회

시간 **O(h + k), h는 트리 높이** · 추가 공간 **O(h)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6536-L6550)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def kthSmallest(self, root: TreeNode, k: int) -> int:
        # 왼쪽 경로를 스택에 쌓고 노드를 꺼내며 k번째로 방문하는 값을 반환한다.
        n = 0
        stack = []
        cur = root
        while cur or stack:
            # inorder, 계속 왼쪽으로 내려간다
            while cur:
                # 먼저 자기를 stack 에 담는다
                stack.append(cur)
                cur = cur.left
            cur = stack.pop()
            n += 1
            if n == k:
                return cur.val
            cur = cur.right
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 스택을 이용한 중위 순회. 시간 **O(h + k), h는 트리 높이** · 추가 공간 **O(h)**.

#### C++

```cpp
#include <vector>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    int kthSmallest(TreeNode* root, int k) {
        vector<TreeNode*> pending;
        TreeNode* current = root;
        while (current || !pending.empty()) {
            while (current) {
                pending.push_back(current);
                current = current->left;
            }
            current = pending.back();
            pending.pop_back();
            if (--k == 0) {
                return current->val;
            }
            current = current->right;
        }
        return 0;
    }
};
```

#### Java

```java
import java.util.*;

// TreeNode는 채점 환경이 제공한다.
class Solution {
    public int kthSmallest(TreeNode root, int k) {
        Deque<TreeNode> pending = new ArrayDeque<>();
        TreeNode current = root;
        while (current != null || !pending.isEmpty()) {
            while (current != null) {
                pending.push(current);
                current = current.left;
            }
            current = pending.pop();
            if (--k == 0) {
                return current.val;
            }
            current = current.right;
        }
        throw new IllegalArgumentException("k exceeds the number of nodes");
    }
}
```

[목차로 돌아가기](#목차)

## 42. Insert Interval (LeetCode 57)

**난이도** 중 (Medium) · **유형** 배열 · 구간

### 문제

시작점 순으로 정렬된 서로 겹치지 않는 닫힌 구간 목록에 newInterval을 삽입하고, 필요하면 병합해 시작점 순 결과를 반환한다.

**제약 조건** 기존 구간 목록은 비어 있을 수 있으며 끝점에서 만나면 병합한다. 0 ≤ intervals.length ≤ 10⁴, 0 ≤ start ≤ end ≤ 10⁵.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L15595-L15677) · [LeetCode 문제](https://leetcode.com/problems/insert-interval/)

### 예시

**예시 1**

```text
입력
intervals = [[1,3],[6,9]], newInterval = [2,5]

반환값
[[1,5],[6,9]]
```

**예시 2**

```text
입력
intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]

반환값
[[1,2],[3,10],[12,16]]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def insert(self, intervals: List[List[int]], newInterval: List[int]) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

새 구간보다 앞선 구간을 기록하고, 겹치는 구간은 새 구간을 늘리는 데 사용한다. 뒤쪽 구간을 만나면 남은 목록을 이어 붙인다.

#### 풀이 1. 한 번 훑으며 새 구간 병합

시간 **O(n)** · 추가 공간 **C++ O(1), Python·Java O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L15633-L15648)

```python
from typing import List


class Solution:
    def insert(self, intervals: List[List[int]], newInterval: List[int]) -> List[List[int]]:
        # 새 구간보다 앞선 구간을 기록하고, 겹치는 구간은 새 구간을 늘리는 데 사용한다. 뒤쪽 구간을 만나면 남은 목록을 이어 붙인다.
        res = []

        for i in range(len(intervals)):
            # 0 새구간 1  2 구간 3  4 구간 5 같은 경우
            if newInterval[1] < intervals[i][0]: # 새 구간 끝이 이번 구간 시작보다 작음: 하나도 안겹침: 이것만 맨 왼쪽에 넣고 그대로 리턴하면 됨
                res.append(newInterval)
                return res + intervals[i:]
            elif newInterval[0] > intervals[i][1]: # 새 구간 시작이 이번 구간 끝보다 큼: 이번 구간만 넣음
                res.append(intervals[i])
            else: # 겹침: 이번 구간과 합치고 다음 구간으로 넘어감
                newInterval = [min(newInterval[0],intervals[i][0]), max(newInterval[1],intervals[i][1])]
        # 0 구간 1  2 구간 3  4 새구간 5 같은 경우: elif 만 타서 마지막 구간이 안더해졌을거니 마지막에 더해줘야 한다
        res.append(newInterval)

        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 한 번 훑으며 새 구간 병합. 시간 **O(n)** · 추가 공간 **C++ O(1), Python·Java O(n)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
        vector<vector<int>> result;
        int start = newInterval[0];
        int end = newInterval[1];
        for (auto current = intervals.begin(); current != intervals.end(); ++current) {
            if (end < (*current)[0]) {
                result.push_back({start, end});
                result.insert(result.end(), current, intervals.end());
                return result;
            }
            if (start > (*current)[1]) {
                result.push_back(*current);
            } else {
                start = min(start, (*current)[0]);
                end = max(end, (*current)[1]);
            }
        }
        result.push_back({start, end});
        return result;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {
        List<int[]> result = new ArrayList<>();
        int start = newInterval[0];
        int end = newInterval[1];
        for (int i = 0; i < intervals.length; i++) {
            int[] interval = intervals[i];
            if (end < interval[0]) {
                result.add(new int[]{start, end});
                for (int j = i; j < intervals.length; j++) {
                    result.add(intervals[j]);
                }
                return result.toArray(new int[0][]);
            }
            if (start > interval[1]) {
                result.add(interval);
            } else {
                start = Math.min(start, interval[0]);
                end = Math.max(end, interval[1]);
            }
        }
        result.add(new int[]{start, end});
        return result.toArray(new int[0][]);
    }
}
```

[목차로 돌아가기](#목차)

## 43. Sliding Window Maximum (LeetCode 239)

**난이도** 상 (Hard) · **유형** 배열 · 슬라이딩 윈도우 · 단조 덱

### 문제

정수 배열에서 길이 k인 창을 왼쪽부터 한 칸씩 옮기며 각 창의 최댓값을 반환한다.

**제약 조건** 1 ≤ k ≤ 배열 길이. 1 ≤ nums.length ≤ 10⁵, −10⁴ ≤ nums[i] ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3736-L3874) · [LeetCode 문제](https://leetcode.com/problems/sliding-window-maximum/)

### 예시

**예시 1**

```text
입력
nums = [1,3,-1,-3,5,3,6,7], k = 3

반환값
[3,3,5,5,6,7]
```

**예시 2**

```text
입력
nums = [1], k = 1

반환값
[1]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def maxSlidingWindow(self, nums: List[int], k: int) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

새 값보다 작은 뒤쪽 후보와 창을 벗어난 앞쪽 후보를 제거한다. 덱의 맨 앞이 현재 최댓값이다.

누락된 콜론과 deque.popleft 메서드명을 고쳤다.

#### 풀이 1. 내림차순 후보 인덱스 덱

시간 **O(n)** · 추가 공간 **O(k)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3796-L3815)

```python
from typing import List


import collections


class Solution:
    def maxSlidingWindow(self, nums: List[int], k: int) -> List[int]:
        # 새 값보다 작은 뒤쪽 후보와 창을 벗어난 앞쪽 후보를 제거한다. 덱의 맨 앞이 현재 최댓값이다.
        output = []
        q = collections.deque() # index
        l=r=0

        while r<len(nums):
            # pop smaller values from q
            while q and nums[q[-1]] < nums[r]:
                q.pop()
            q.append(r)

            # remove left val from window
            if l > q[0]:
                q.popleft()

            if (r+1) >= k:
                output.append(nums[q[0]])
                l += 1
            r += 1
        return output
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 내림차순 후보 인덱스 덱. 시간 **O(n)** · 추가 공간 **O(k)**.

#### C++

```cpp
#include <deque>
#include <vector>

using namespace std;

class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        deque<int> window;
        vector<int> result;
        for (int right = 0; right < static_cast<int>(nums.size()); ++right) {
            while (!window.empty() && nums[window.back()] < nums[right]) {
                window.pop_back();
            }
            window.push_back(right);
            int left = right - k + 1;
            if (window.front() < left) {
                window.pop_front();
            }
            if (left >= 0) {
                result.push_back(nums[window.front()]);
            }
        }
        return result;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        Deque<Integer> window = new ArrayDeque<>();
        int[] result = new int[nums.length - k + 1];
        for (int right = 0; right < nums.length; right++) {
            while (!window.isEmpty() && nums[window.peekLast()] < nums[right]) {
                window.removeLast();
            }
            window.addLast(right);
            int left = right - k + 1;
            if (window.peekFirst() < left) {
                window.removeFirst();
            }
            if (left >= 0) {
                result[left] = nums[window.peekFirst()];
            }
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 44. Largest Rectangle in Histogram (LeetCode 84)

**난이도** 상 (Hard) · **유형** 배열 · 단조 스택

### 문제

너비가 모두 1인 막대들의 높이 배열이 주어질 때, 히스토그램 안에서 만들 수 있는 가장 큰 직사각형의 면적을 반환한다.

**제약 조건** 막대 높이는 0 이상이다. 1 ≤ heights.length ≤ 10⁵, 0 ≤ heights[i] ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1383-L1517) · [LeetCode 문제](https://leetcode.com/problems/largest-rectangle-in-histogram/)

### 예시

**예시 1**

```text
입력
heights = [2,1,5,6,2,3]

반환값
10
```

**예시 2**

```text
입력
heights = [2,4]

반환값
4
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def largestRectangleArea(self, heights: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

더 낮은 막대를 만나면 더 높은 후보의 오른쪽 경계를 확정하고 면적을 구한다. 낮은 막대는 앞서 꺼낸 후보의 가장 이른 시작점까지 뻗을 수 있다.

누락된 콜론을 보완하고, 스택에 현재 막대의 높이를 기록하도록 고쳤다.

#### 풀이 1. 높이와 시작 위치를 쌓는 단조 스택

시간 **O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1445-L1461)

```python
from typing import List


class Solution:
    def largestRectangleArea(self, heights: List[int]) -> int:
        # 더 낮은 막대를 만나면 더 높은 후보의 오른쪽 경계를 확정하고 면적을 구한다. 낮은 막대는 앞서 꺼낸 후보의 가장 이른 시작점까지 뻗을 수 있다.
        maxArea = 0
        stack = [] # pair: (index, height)
        for i,h in enumerate(heights):
            start = i
            # 스택이 안비었고 스택 탑이 새 높이보다 크다
            while stack and stack[-1][1] > h:
                index, height = stack.pop()
                maxArea = max(maxArea, height * (i - index))
                # 넣을 index 를 팝한 위치로 갱신
                start = index
            stack.append((start, h))

        # 스택에 남은걸로 계산. 너비는 배열 끝에서 저장된 index 까지의 차이
        for i, h in stack:
            maxArea = max(maxArea, h * (len(heights) -i))
        return maxArea
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 높이와 시작 위치를 쌓는 단조 스택. 시간 **O(n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <algorithm>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    int largestRectangleArea(vector<int>& heights) {
        vector<pair<int, int>> pending;
        int best = 0;
        int n = static_cast<int>(heights.size());
        for (int i = 0; i < n; ++i) {
            int start = i;
            while (!pending.empty() && pending.back().second > heights[i]) {
                auto [index, height] = pending.back();
                pending.pop_back();
                best = max(best, height * (i - index));
                start = index;
            }
            pending.push_back({start, heights[i]});
        }
        for (auto [start, height] : pending) {
            best = max(best, height * (n - start));
        }
        return best;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int largestRectangleArea(int[] heights) {
        Deque<int[]> pending = new ArrayDeque<>();
        int best = 0;
        for (int i = 0; i < heights.length; i++) {
            int start = i;
            while (!pending.isEmpty() && pending.peek()[1] > heights[i]) {
                int[] bar = pending.pop();
                best = Math.max(best, bar[1] * (i - bar[0]));
                start = bar[0];
            }
            pending.push(new int[]{start, heights[i]});
        }
        for (int[] bar : pending) {
            best = Math.max(best, bar[1] * (heights.length - bar[0]));
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 45. Trapping Rain Water (LeetCode 42)

**난이도** 상 (Hard) · **유형** 배열 · 두 포인터

### 문제

너비 1인 막대들의 높이가 주어질 때, 비가 온 뒤 막대 사이에 고이는 물의 총량을 반환한다.

**제약 조건** 막대 높이는 음이 아니다. 1 ≤ height.length ≤ 2 × 10⁴, 0 ≤ height[i] ≤ 10⁵.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7471-L7605) · [LeetCode 문제](https://leetcode.com/problems/trapping-rain-water/)

### 예시

**예시 1**

```text
입력
height = [0,1,0,2,1,0,1,3,2,1,2,1]

반환값
6
```

**예시 2**

```text
입력
height = [4,2,0,3,2,5]

반환값
9
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def trap(self, height: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

양끝에서 지금까지의 최대 높이를 관리한다. 낮은 쪽 최대 높이로 다음 칸의 수량을 확정한다.

#### 풀이 1. 양끝의 최대 높이 추적

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7513-L7528)

```python
from typing import List


class Solution:
    def trap(self, height: List[int]) -> int:
        # 양끝에서 지금까지의 최대 높이를 관리한다. 낮은 쪽 최대 높이로 다음 칸의 수량을 확정한다.
        if not height:
            return 0
        l,r = 0,len(height)-1
        leftMax,rightMax = height[l],height[r]
        res = 0
        while l<r:
            if leftMax < rightMax:
                l += 1
                leftMax = max(leftMax, height[l])
                res += leftMax - height[l]
            else:
                r -= 1
                rightMax = max(rightMax, height[r])
                res += rightMax - height[r]
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 양끝의 최대 높이 추적. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    int trap(vector<int>& height) {
        if (height.empty()) {
            return 0;
        }
        int left = 0;
        int right = static_cast<int>(height.size()) - 1;
        int leftMax = height[left];
        int rightMax = height[right];
        int answer = 0;
        while (left < right) {
            if (leftMax < rightMax) {
                ++left;
                leftMax = max(leftMax, height[left]);
                answer += leftMax - height[left];
            } else {
                --right;
                rightMax = max(rightMax, height[right]);
                answer += rightMax - height[right];
            }
        }
        return answer;
    }
};
```

#### Java

```java
class Solution {
    public int trap(int[] height) {
        if (height.length == 0) {
            return 0;
        }
        int left = 0;
        int right = height.length - 1;
        int leftMax = height[left];
        int rightMax = height[right];
        int answer = 0;
        while (left < right) {
            if (leftMax < rightMax) {
                left++;
                leftMax = Math.max(leftMax, height[left]);
                answer += leftMax - height[left];
            } else {
                right--;
                rightMax = Math.max(rightMax, height[right]);
                answer += rightMax - height[right];
            }
        }
        return answer;
    }
}
```

[목차로 돌아가기](#목차)

## 46. Minimum Window Substring (LeetCode 76)

**난이도** 상 (Hard) · **유형** 문자열 · 슬라이딩 윈도우 · 해시맵

### 문제

t의 각 문자가 필요한 횟수 이상 들어 있는 s의 가장 짧은 연속 부분 문자열을 반환한다. 없으면 빈 문자열을 반환한다.

**제약 조건** 같은 문자가 t에 여러 번 등장할 수 있다. 번역 코드의 문자표는 영문 대소문자 입력을 기준으로 한다. 1 ≤ s.length, t.length ≤ 10⁵. 두 문자열은 영문 대소문자로 이루어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5120-L5251) · [LeetCode 문제](https://leetcode.com/problems/minimum-window-substring/)

### 예시

**예시 1**

```text
입력
s = "ADOBECODEBANC", t = "ABC"

반환값
"BANC"
```

**예시 2**

```text
입력
s = "a", t = "a"

반환값
"a"
```

**예시 3**

```text
입력
s = "a", t = "aa"

반환값
""
```

### Python 보일러플레이트

```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

오른쪽을 확장해 필요한 문자 종류의 빈도를 모두 충족하면, 조건이 깨지기 전까지 왼쪽을 줄이며 최단 길이를 기록한다.

콜론을 복구하고 이미 조건을 충족한 창에서도 왼쪽을 계속 줄이도록 축소 루프의 들여쓰기를 고쳤다.

#### 풀이 1. 필요한 빈도를 충족한 창 축소

시간 **평균 O(m + n)** · 추가 공간 **O(k), k는 문자 종류 수**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5207-L5241)

```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        # 오른쪽을 확장해 필요한 문자 종류의 빈도를 모두 충족하면, 조건이 깨지기 전까지 왼쪽을 줄이며 최단 길이를 기록한다.
        if t == "": return ""

        countT, window = {},{}

        # t 맵 구성
        for c in t:
            countT[c] = 1+countT.get(c,0)

        have,need = 0, len(countT) # 해시맵 글자수
        res, resLen = [-1,-1], float("infinity")
        l = 0
        for r in range(len(s)):
            c = s[r]
            # 윈도우 갱신
            window[c] = 1 + window.get(c,0)

            # 이게 지금 찾는 글자고 나온 횟수가 같나
            if c in countT and window[c] == countT[c]:
                # have 증가
                have += 1

            while have == need:
                # update our result
                if (r-l+1) < resLen:
                    res = [l,r]
                    resLen = r-l+1
                # pop from the left of our window
                window[s[l]] -= 1
                # 지금 뺀게 필요한 글자였다면 have 를 줄인다
                if s[l] in countT and window[s[l]] < countT[s[l]]:
                    have -= 1
                l += 1
        l,r = res
        return s[l:r+1] if resLen != float("infinity") else ""
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 필요한 빈도를 충족한 창 축소. 시간 **평균 O(m + n)** · 추가 공간 **O(k), k는 문자 종류 수**.

#### C++

```cpp
#include <array>
#include <string>

using namespace std;

class Solution {
public:
    string minWindow(string s, string t) {
        if (t.empty()) {
            return "";
        }
        array<int, 128> required{}, window{};
        int need = 0;
        for (unsigned char c : t) {
            if (required[c]++ == 0) {
                ++need;
            }
        }
        int have = 0;
        int left = 0;
        int bestStart = 0;
        int bestLength = static_cast<int>(s.size()) + 1;
        for (int right = 0; right < static_cast<int>(s.size()); ++right) {
            unsigned char added = s[right];
            if (++window[added] == required[added]) {
                ++have;
            }
            while (have == need) {
                if (right - left + 1 < bestLength) {
                    bestStart = left;
                    bestLength = right - left + 1;
                }
                unsigned char removed = s[left++];
                if (window[removed]-- == required[removed]) {
                    --have;
                }
            }
        }
        return bestLength <= static_cast<int>(s.size()) ? s.substr(bestStart, bestLength) : "";
    }
};
```

#### Java

```java
class Solution {
    public String minWindow(String s, String t) {
        if (t.isEmpty()) {
            return "";
        }
        int[] required = new int[128];
        int[] window = new int[128];
        int need = 0;
        for (int i = 0; i < t.length(); i++) {
            if (required[t.charAt(i)]++ == 0) {
                need++;
            }
        }
        int have = 0;
        int left = 0;
        int bestStart = 0;
        int bestLength = s.length() + 1;
        for (int right = 0; right < s.length(); right++) {
            char added = s.charAt(right);
            if (++window[added] == required[added]) {
                have++;
            }
            while (have == need) {
                if (right - left + 1 < bestLength) {
                    bestStart = left;
                    bestLength = right - left + 1;
                }
                char removed = s.charAt(left++);
                if (window[removed]-- == required[removed]) {
                    have--;
                }
            }
        }
        return bestLength <= s.length() ? s.substring(bestStart, bestStart + bestLength) : "";
    }
}
```

[목차로 돌아가기](#목차)

## 47. LRU Cache (LeetCode 146)

**난이도** 중 (Medium) · **유형** 자료구조 설계 · 해시맵 · 이중 연결 리스트

### 문제

양의 용량을 가진 LRUCache를 구현한다. get(key)는 값 또는 −1을 반환하고 put(key, value)는 삽입 또는 갱신한다. 용량을 넘으면 가장 오래 사용하지 않은 키를 제거한다.

**제약 조건** get과 put은 평균 O(1)이어야 한다. 조회에 성공하거나 키를 갱신하면 최근 사용 상태가 바뀐다. 1 ≤ capacity ≤ 3,000, 0 ≤ key ≤ 10⁴, 0 ≤ value ≤ 10⁵. 연산은 최대 2 × 10⁵회다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L894-L1016) · [LeetCode 문제](https://leetcode.com/problems/lru-cache/)

### 예시

**예시 1**

```text
입력
["LRUCache", "put", "put", "get", "put", "get", "put", "get", "get", "get"]
[[2], [1, 1], [2, 2], [1], [3, 3], [2], [4, 4], [1], [3], [4]]

반환값
[null, null, null, 1, null, -1, null, -1, 3, 4]
```

생성자와 put 연산의 출력은 null이다.

### Python 보일러플레이트

```python
class LRUCache:
    def __init__(self, capacity: int):
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def get(self, key: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def put(self, key: int, value: int) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

해시맵으로 노드를 즉시 찾고 접근한 노드를 최근 사용 쪽으로 옮긴다. 용량 초과 시 반대쪽 노드를 제거한다.

노드와 캐시 생성자에 __init__ 이름을 복구했다.

#### 풀이 1. 해시맵과 이중 연결 리스트

시간 **연산당 평균 O(1)** · 추가 공간 **O(capacity)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L965-L1007)

```python
class Node:
    def __init__(self,key,val):
        self.key, self.val = key, val
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache = {} # map key to node
        # left = least recent, right = most recent
        self.left, self.right = Node(0,0), Node(0,0)
        self.left.next, self.right.prev = self.right, self.left

    # remove node from list
    def remove(self, node):
        prev, next = node.prev, node.next
        prev.next, next.prev = next, prev

    # insert node at right
    def insert(self, node):
        prev, next = self.right.prev, self.right
        prev.next = next.prev = node
        node.next, node.prev = next, prev

    # 조회한 노드를 가장 최근 위치로 옮긴다.
    def get(self, key: int) -> int:
        if key in self.cache:
            # update most recent
            self.remove(self.cache[key])
            self.insert(self.cache[key])
            return self.cache[key].val
        return -1

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.remove(self.cache[key])
        self.cache[key] = Node(key, value)
        self.insert(self.cache[key])

        if len(self.cache) > self.cap:
            # remove from the list and delete(evict) the LRU from the hashmap
            lru = self.left.next
            self.remove(lru)
            del self.cache[lru.key]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 해시맵과 이중 연결 리스트. 시간 **연산당 평균 O(1)** · 추가 공간 **O(capacity)**.

C++은 이중 연결 리스트인 std::list를 사용하고 Java는 원문처럼 센티널이 있는 이중 연결 리스트를 구현했다.

#### C++

```cpp
#include <iterator>
#include <list>
#include <unordered_map>
#include <utility>

using namespace std;

class LRUCache {
private:
    using Entry = pair<int, int>;
    using Position = list<Entry>::iterator;

    int capacity;
    list<Entry> order;
    unordered_map<int, Position> cache;

public:
    LRUCache(int capacity) : capacity(capacity) {}

    int get(int key) {
        auto found = cache.find(key);
        if (found == cache.end()) {
            return -1;
        }
        order.splice(order.end(), order, found->second);
        return found->second->second;
    }

    void put(int key, int value) {
        auto found = cache.find(key);
        if (found != cache.end()) {
            found->second->second = value;
            order.splice(order.end(), order, found->second);
            return;
        }
        order.emplace_back(key, value);
        cache[key] = prev(order.end());
        if (static_cast<int>(order.size()) > capacity) {
            cache.erase(order.front().first);
            order.pop_front();
        }
    }
};
```

#### Java

```java
import java.util.*;

class LRUCache {
    private static class Node {
        final int key;
        int value;
        Node prev;
        Node next;

        Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;
    private final Map<Integer, Node> cache = new HashMap<>();
    private final Node oldest = new Node(0, 0);
    private final Node newest = new Node(0, 0);

    public LRUCache(int capacity) {
        this.capacity = capacity;
        oldest.next = newest;
        newest.prev = oldest;
    }

    public int get(int key) {
        Node node = cache.get(key);
        if (node == null) {
            return -1;
        }
        remove(node);
        addRecent(node);
        return node.value;
    }

    public void put(int key, int value) {
        Node node = cache.get(key);
        if (node == null) {
            node = new Node(key, value);
            cache.put(key, node);
        } else {
            remove(node);
            node.value = value;
        }
        addRecent(node);
        if (cache.size() > capacity) {
            Node lru = oldest.next;
            remove(lru);
            cache.remove(lru.key);
        }
    }

    private void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void addRecent(Node node) {
        node.prev = newest.prev;
        node.next = newest;
        newest.prev.next = node;
        newest.prev = node;
    }
}
```

[목차로 돌아가기](#목차)

## 48. Network Delay Time (LeetCode 743)

**난이도** 중 (Medium) · **유형** 가중 유향 그래프 · 다익스트라 · 최소 힙

### 문제

times의 [u, v, w]가 u에서 v로 가는 가중치 w의 간선일 때, 노드 k가 보낸 신호가 1부터 n까지 모든 노드에 도착하는 최소 시간을 구한다. 도달할 수 없는 노드가 있으면 −1을 반환한다.

**제약 조건** 간선 가중치는 0 이상이다. 1 ≤ k ≤ n ≤ 100, 1 ≤ times.length ≤ 6,000, 0 ≤ w ≤ 100. 자기 루프와 중복 간선은 없다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L8627-L8775) · [LeetCode 문제](https://leetcode.com/problems/network-delay-time/)

### 예시

**예시 1**

```text
입력
times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2

반환값
2
```

**예시 2**

```text
입력
times = [[1,2,1]], n = 2, k = 1

반환값
1
```

**예시 3**

```text
입력
times = [[1,2,1]], n = 2, k = 2

반환값
-1
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def networkDelayTime(self, times: List[List[int]], n: int, k: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

시작점에서의 도달 시간이 가장 짧은 후보를 꺼낸다. 방문하지 않은 노드의 거리를 확정하고 그 이웃을 힙에 넣는다.

간선 입력 times를 가리키도록 변수명을 고쳤다.

#### 풀이 1. 최소 힙으로 다익스트라

시간 **O(V + E log(E + 1))** · 추가 공간 **O(V + E)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L8691-L8713)

```python
from typing import List


import collections


import heapq


class Solution:
    def networkDelayTime(self, times: List[List[int]], n: int, k: int) -> int:
        # 시작점에서의 도달 시간이 가장 짧은 후보를 꺼낸다. 방문하지 않은 노드의 거리를 확정하고 그 이웃을 힙에 넣는다.
        edges = collections.defaultdict(list)
        # 인접 그래프
        for u,v,w in times:
            edges[u].append((v,w))

        minHeap = [(0,k)] # 시작 노드를 넣는다
        visit = set()
        t = 0

        while minHeap:
            w1,n1 = heapq.heappop(minHeap) # 최소힙에서 가장 거리가 가까운 노드, 시간을 꺼낸다
            if n1 in visit: # 이미 들른 곳이면 버린다
                continue
            visit.add(n1)
            t = max(t,w1)

            # 인접한 모든 노드 정보를 힙에 넣는다
            for n2,w2 in edges[n1]:
                if n2 not in visit:
                    heapq.heappush(minHeap,(w2+w1,n2)) # 넣는건 단순히 노드 사이 거리가 아니라 시작점부터의 거리다
        # 모든 곳을 갔을 때만 그 길이 리턴
        return t if len(visit) == n else -1
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 최소 힙으로 다익스트라. 시간 **O(V + E log(E + 1))** · 추가 공간 **O(V + E)**.

#### C++

```cpp
#include <functional>
#include <queue>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    int networkDelayTime(vector<vector<int>>& times, int n, int k) {
        vector<vector<pair<int, int>>> graph(n + 1);
        for (const auto& edge : times) {
            graph[edge[0]].push_back({edge[1], edge[2]});
        }
        using State = pair<int, int>;
        priority_queue<State, vector<State>, greater<State>> pending;
        pending.push({0, k});
        vector<bool> visited(n + 1);
        int reached = 0;
        int answer = 0;
        while (!pending.empty()) {
            auto [time, node] = pending.top();
            pending.pop();
            if (visited[node]) {
                continue;
            }
            visited[node] = true;
            ++reached;
            answer = time;
            for (auto [neighbor, weight] : graph[node]) {
                if (!visited[neighbor]) {
                    pending.push({time + weight, neighbor});
                }
            }
        }
        return reached == n ? answer : -1;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    public int networkDelayTime(int[][] times, int n, int k) {
        List<List<int[]>> graph = new ArrayList<>();
        for (int i = 0; i <= n; i++) {
            graph.add(new ArrayList<>());
        }
        for (int[] edge : times) {
            graph.get(edge[0]).add(new int[]{edge[1], edge[2]});
        }
        PriorityQueue<int[]> pending = new PriorityQueue<>(Comparator.comparingInt(state -> state[0]));
        pending.add(new int[]{0, k});
        boolean[] visited = new boolean[n + 1];
        int reached = 0;
        int answer = 0;
        while (!pending.isEmpty()) {
            int[] state = pending.remove();
            int time = state[0];
            int node = state[1];
            if (visited[node]) {
                continue;
            }
            visited[node] = true;
            reached++;
            answer = time;
            for (int[] edge : graph.get(node)) {
                if (!visited[edge[0]]) {
                    pending.add(new int[]{time + edge[1], edge[0]});
                }
            }
        }
        return reached == n ? answer : -1;
    }
}
```

[목차로 돌아가기](#목차)

## 49. Edit Distance (LeetCode 72)

**난이도** 중 (Medium) · **유형** 문자열 · 2차원 동적 계획법

### 문제

삽입, 삭제, 교체로 word1을 word2로 바꾸는 최소 연산 횟수를 반환한다. 한 연산은 문자 하나에 적용된다.

**제약 조건** 두 문자열은 영문 소문자로 이루어지며 비어 있을 수 있다. 0 ≤ word1.length, word2.length ≤ 500.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L9146-L9286) · [LeetCode 문제](https://leetcode.com/problems/edit-distance/)

### 예시

**예시 1**

```text
입력
word1 = "horse", word2 = "ros"

반환값
3
```

**예시 2**

```text
입력
word1 = "intention", word2 = "execution"

반환값
5
```

### Python 보일러플레이트

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

같은 문자는 두 인덱스를 함께 넘긴다. 다르면 삽입·삭제·교체 다음 상태 중 가장 작은 값에 1을 더한다.

경계 행·열을 먼저 채운 뒤, 문자열 인덱스 범위 안에서만 문자를 비교하도록 루프 시작점을 고쳤다.

#### 풀이 1. 접미사 쌍의 편집 거리 DP

시간 **O((m + 1)(n + 1))** · 추가 공간 **O((m + 1)(n + 1))**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L9219-L9234)

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        # 같은 문자는 두 인덱스를 함께 넘긴다. 다르면 삽입·삭제·교체 다음 상태 중 가장 작은 값에 1을 더한다.
        # 2차원 배열 생성
        cache = [[float("inf")]*(len(word2)+1) for i in range(len(word1)+1)]

        for j in range(len(word2)+1):
            cache[len(word1)][j] = len(word2)-j
        for i in range(len(word1)+1):
            cache[i][len(word2)] = len(word1)-i
        # 여기선 거꾸로 푼다
        for i in range(len(word1)-1,-1,-1):
            for j in range(len(word2)-1,-1,-1):
                if word1[i] == word2[j]:
                    cache[i][j] = cache[i+1][j+1]
                else:
                    cache[i][j] = 1 + min(cache[i+1][j],cache[i][j+1],cache[i+1][j+1])
        return cache[0][0]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 접미사 쌍의 편집 거리 DP. 시간 **O((m + 1)(n + 1))** · 추가 공간 **O((m + 1)(n + 1))**.

#### C++

```cpp
#include <algorithm>
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    int minDistance(string word1, string word2) {
        int m = static_cast<int>(word1.size());
        int n = static_cast<int>(word2.size());
        vector<vector<int>> dp(m + 1, vector<int>(n + 1));
        for (int i = 0; i <= m; ++i) {
            dp[i][n] = m - i;
        }
        for (int j = 0; j <= n; ++j) {
            dp[m][j] = n - j;
        }
        for (int i = m - 1; i >= 0; --i) {
            for (int j = n - 1; j >= 0; --j) {
                if (word1[i] == word2[j]) {
                    dp[i][j] = dp[i + 1][j + 1];
                } else {
                    dp[i][j] = 1 + min({dp[i + 1][j], dp[i][j + 1], dp[i + 1][j + 1]});
                }
            }
        }
        return dp[0][0];
    }
};
```

#### Java

```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length();
        int n = word2.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 0; i <= m; i++) {
            dp[i][n] = m - i;
        }
        for (int j = 0; j <= n; j++) {
            dp[m][j] = n - j;
        }
        for (int i = m - 1; i >= 0; i--) {
            for (int j = n - 1; j >= 0; j--) {
                if (word1.charAt(i) == word2.charAt(j)) {
                    dp[i][j] = dp[i + 1][j + 1];
                } else {
                    dp[i][j] = 1 + Math.min(dp[i + 1][j], Math.min(dp[i][j + 1], dp[i + 1][j + 1]));
                }
            }
        }
        return dp[0][0];
    }
}
```

[목차로 돌아가기](#목차)

## 50. Counting Bits (LeetCode 338)

**난이도** 하 (Easy) · **유형** 비트 · 동적 계획법

### 문제

0부터 n까지 각 정수를 이진수로 썼을 때 1의 개수를 ans[i]에 담아 반환한다.

**제약 조건** n은 0 이상이다. 0 ≤ n ≤ 10⁵.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12410-L12490) · [LeetCode 문제](https://leetcode.com/problems/counting-bits/)

### 예시

**예시 1**

```text
입력
n = 2

반환값
[0,1,1]
```

**예시 2**

```text
입력
n = 5

반환값
[0,1,1,2,1,2]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def countBits(self, n: int) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 수 이하의 가장 큰 2의 거듭제곱을 빼면 가장 높은 1비트 하나가 사라진다. 나머지의 답에 1을 더한다.

#### 풀이 1. 가장 큰 2의 거듭제곱을 빼는 DP

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12466-L12473)

```python
from typing import List


class Solution:
    def countBits(self, n: int) -> List[int]:
        # 현재 수 이하의 가장 큰 2의 거듭제곱을 빼면 가장 높은 1비트 하나가 사라진다. 나머지의 답에 1을 더한다.
        dp = [0]*(n+1)
        offset = 1
        for i in range(1,n+1):
            if offset*2 == i:
                offset = i
            dp[i] = 1+dp[i-offset]
        return dp
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 가장 큰 2의 거듭제곱을 빼는 DP. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    vector<int> countBits(int n) {
        vector<int> result(n + 1);
        int offset = 1;
        for (int i = 1; i <= n; ++i) {
            if (offset * 2 == i) {
                offset = i;
            }
            result[i] = 1 + result[i - offset];
        }
        return result;
    }
};
```

#### Java

```java
class Solution {
    public int[] countBits(int n) {
        int[] result = new int[n + 1];
        int offset = 1;
        for (int i = 1; i <= n; i++) {
            if (offset * 2 == i) {
                offset = i;
            }
            result[i] = 1 + result[i - offset];
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)
