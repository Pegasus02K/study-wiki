# misc_algo3 알고리즘 문제 50선 · 2권

## 목차

| 순위 | 문제 | 난이도 | 유형 |
| ---: | --- | --- | --- |
| 51 | [Binary Search · 704](#51-binary-search-leetcode-704) | 하 (Easy) | 이진 탐색 · 배열 |
| 52 | [Valid Palindrome · 125](#52-valid-palindrome-leetcode-125) | 하 (Easy) | 문자열 · 두 포인터 |
| 53 | [Two Sum II - Input Array Is Sorted · 167](#53-two-sum-ii---input-array-is-sorted-leetcode-167) | 중 (Medium) | 정렬 배열 · 두 포인터 |
| 54 | [Sort Colors · 75](#54-sort-colors-leetcode-75) | 중 (Medium) | 배열 · 제자리 분할 |
| 55 | [Set Matrix Zeroes · 73](#55-set-matrix-zeroes-leetcode-73) | 중 (Medium) | 행렬 · 제자리 표시 |
| 56 | [Spiral Matrix · 54](#56-spiral-matrix-leetcode-54) | 중 (Medium) | 행렬 · 경계 순회 |
| 57 | [Rotate Image · 48](#57-rotate-image-leetcode-48) | 중 (Medium) | 행렬 · 제자리 회전 |
| 58 | [Find Minimum in Rotated Sorted Array · 153](#58-find-minimum-in-rotated-sorted-array-leetcode-153) | 중 (Medium) | 이진 탐색 · 회전 배열 |
| 59 | [Koko Eating Bananas · 875](#59-koko-eating-bananas-leetcode-875) | 중 (Medium) | 이진 탐색 · 매개변수 탐색 |
| 60 | [Longest Repeating Character Replacement · 424](#60-longest-repeating-character-replacement-leetcode-424) | 중 (Medium) | 문자열 · 슬라이딩 윈도우 |
| 61 | [Permutation in String · 567](#61-permutation-in-string-leetcode-567) | 중 (Medium) | 문자열 · 고정 길이 슬라이딩 윈도우 |
| 62 | [Minimum Size Subarray Sum · 209](#62-minimum-size-subarray-sum-leetcode-209) | 중 (Medium) | 배열 · 가변 길이 슬라이딩 윈도우 |
| 63 | [Find All Anagrams in a String · 438](#63-find-all-anagrams-in-a-string-leetcode-438) | 중 (Medium) | 문자열 · 슬라이딩 윈도우 · 빈도표 |
| 64 | [Add Two Numbers · 2](#64-add-two-numbers-leetcode-2) | 중 (Medium) | 연결 리스트 · 자리 올림 |
| 65 | [Merge k Sorted Lists · 23](#65-merge-k-sorted-lists-leetcode-23) | 상 (Hard) | 연결 리스트 · 분할 정복 |
| 66 | [Palindrome Linked List · 234](#66-palindrome-linked-list-leetcode-234) | 하 (Easy) | 연결 리스트 · 두 포인터 · 역순 |
| 67 | [Reorder List · 143](#67-reorder-list-leetcode-143) | 중 (Medium) | 연결 리스트 · 두 포인터 |
| 68 | [Diameter of Binary Tree · 543](#68-diameter-of-binary-tree-leetcode-543) | 하 (Easy) | 이진 트리 · 후위 DFS |
| 69 | [Balanced Binary Tree · 110](#69-balanced-binary-tree-leetcode-110) | 하 (Easy) | 이진 트리 · 후위 DFS |
| 70 | [Binary Tree Right Side View · 199](#70-binary-tree-right-side-view-leetcode-199) | 중 (Medium) | 이진 트리 · BFS |
| 71 | [Construct Binary Tree from Preorder and Inorder Traversal · 105](#71-construct-binary-tree-from-preorder-and-inorder-traversal-leetcode-105) | 중 (Medium) | 이진 트리 · 재귀 · 분할 정복 |
| 72 | [Binary Tree Maximum Path Sum · 124](#72-binary-tree-maximum-path-sum-leetcode-124) | 상 (Hard) | 이진 트리 · 후위 DFS · 동적 계획법 |
| 73 | [Course Schedule II · 210](#73-course-schedule-ii-leetcode-210) | 중 (Medium) | 유향 그래프 · 위상 정렬 · DFS |
| 74 | [Pacific Atlantic Water Flow · 417](#74-pacific-atlantic-water-flow-leetcode-417) | 중 (Medium) | 격자 · 역방향 DFS |
| 75 | [Max Area of Island · 695](#75-max-area-of-island-leetcode-695) | 중 (Medium) | 격자 · DFS |
| 76 | [Shortest Path in Binary Matrix · 1091](#76-shortest-path-in-binary-matrix-leetcode-1091) | 중 (Medium) | 격자 · BFS · 최단 경로 |
| 77 | [Redundant Connection · 684](#77-redundant-connection-leetcode-684) | 중 (Medium) | 무향 그래프 · 유니온 파인드 |
| 78 | [Word Ladder · 127](#78-word-ladder-leetcode-127) | 상 (Hard) | 문자열 그래프 · BFS |
| 79 | [Min Cost to Connect All Points · 1584](#79-min-cost-to-connect-all-points-leetcode-1584) | 중 (Medium) | 가중 무향 그래프 · 최소 신장 트리 · 프림 |
| 80 | [Kth Largest Element in an Array · 215](#80-kth-largest-element-in-an-array-leetcode-215) | 중 (Medium) | 배열 · 퀵셀렉트 |
| 81 | [Top K Frequent Elements · 347](#81-top-k-frequent-elements-leetcode-347) | 중 (Medium) | 해시맵 · 버킷 |
| 82 | [Find Median from Data Stream · 295](#82-find-median-from-data-stream-leetcode-295) | 상 (Hard) | 자료구조 설계 · 최소 힙 · 최대 힙 |
| 83 | [K Closest Points to Origin · 973](#83-k-closest-points-to-origin-leetcode-973) | 중 (Medium) | 기하 · 최소 힙 |
| 84 | [Jump Game · 55](#84-jump-game-leetcode-55) | 중 (Medium) | 배열 · 그리디 |
| 85 | [Jump Game II · 45](#85-jump-game-ii-leetcode-45) | 중 (Medium) | 배열 · 그리디 |
| 86 | [Non-overlapping Intervals · 435](#86-non-overlapping-intervals-leetcode-435) | 중 (Medium) | 정렬 · 구간 · 그리디 |
| 87 | [Gas Station · 134](#87-gas-station-leetcode-134) | 중 (Medium) | 배열 · 그리디 · 순환 |
| 88 | [Partition Labels · 763](#88-partition-labels-leetcode-763) | 중 (Medium) | 문자열 · 그리디 |
| 89 | [House Robber II · 213](#89-house-robber-ii-leetcode-213) | 중 (Medium) | 배열 · 원형 동적 계획법 |
| 90 | [Maximum Product Subarray · 152](#90-maximum-product-subarray-leetcode-152) | 중 (Medium) | 배열 · 동적 계획법 |
| 91 | [Longest Palindromic Substring · 5](#91-longest-palindromic-substring-leetcode-5) | 중 (Medium) | 문자열 · 중심 확장 |
| 92 | [Word Break · 139](#92-word-break-leetcode-139) | 중 (Medium) | 문자열 · 동적 계획법 |
| 93 | [Coin Change 2 · 518](#93-coin-change-2-leetcode-518) | 중 (Medium) | 동적 계획법 · 무한 배낭 |
| 94 | [Decode Ways · 91](#94-decode-ways-leetcode-91) | 중 (Medium) | 문자열 · 동적 계획법 |
| 95 | [Maximal Square · 221](#95-maximal-square-leetcode-221) | 중 (Medium) | 행렬 · 메모이제이션 · 동적 계획법 |
| 96 | [Letter Combinations of a Phone Number · 17](#96-letter-combinations-of-a-phone-number-leetcode-17) | 중 (Medium) | 문자열 · 백트래킹 |
| 97 | [Word Search · 79](#97-word-search-leetcode-79) | 중 (Medium) | 격자 · 백트래킹 |
| 98 | [Palindrome Partitioning · 131](#98-palindrome-partitioning-leetcode-131) | 중 (Medium) | 문자열 · 백트래킹 · 회문 |
| 99 | [Design Add and Search Words Data Structure · 211](#99-design-add-and-search-words-data-structure-leetcode-211) | 중 (Medium) | 트라이 · 자료구조 설계 · DFS |
| 100 | [Single Number · 136](#100-single-number-leetcode-136) | 하 (Easy) | 배열 · 비트 연산 |

[보너스 6문제](#보너스-6문제)

### 선정 기준과 읽는 법

1권에서 다룬 50문제를 제외하고, 여러 문제에 적용할 수 있는 풀이 패턴과 1권에서 다룬 유형의 확장성을 기준으로 51~100번을 골랐다. 난이도는 위키의 표기를 우선했고, 표기가 없는 경우 LeetCode의 난이도 분류를 따랐다.

각 문제는 본문과 제약 조건, 위키 예시, Python 보일러플레이트, 주석을 단 원문 Python 풀이 순서로 구성했다. 같은 문제가 위키에 다시 나오는 경우에도 해당 Python 코드를 포함했다. C++17과 Java 17 구현에는 선택한 Python 풀이 번호를 표시했다. 추가 공간 복잡도는 별도 설명이 없으면 반환 결과를 제외한 값이다.

[1권 · 1~50번](misc_algo3-50-problems.md) · [Study Wiki 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt)

## 51. Binary Search (LeetCode 704)

**난이도** 하 (Easy) · **유형** 이진 탐색 · 배열

### 문제

오름차순 정수 배열 nums에서 target의 인덱스를 찾는다. 값이 없으면 −1을 반환한다.

**제약 조건** 1 ≤ nums.length ≤ 10⁴, −10⁴ < nums[i], target < 10⁴. 원소는 유일하며 O(log n) 시간이 요구된다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L25564-L25621) · [LeetCode 문제](https://leetcode.com/problems/binary-search/)

### 예시

**예시 1**

```text
입력
nums = [-1,0,3,5,9,12], target = 9

반환값
4
```

**예시 2**

```text
입력
nums = [-1,0,3,5,9,12], target = 2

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

가운데 값을 비교하고 target이 들어갈 수 없는 절반을 버린다.

#### 풀이 1. 경계가 포함된 이진 탐색

시간 **O(log n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L25600-L25610)

```python
from typing import List


class Solution:
    def search(self, nums: List[int], target: int) -> int:
        # 가운데 값을 비교하고 target이 들어갈 수 없는 절반을 버린다.
        l,r = 0, len(nums)-1
        while l<=r:
            m = l+((r-l)//2)
            if nums[m] == target:
                return m
            elif nums[m] < target:
                l = m+1
            else:
                r = m-1
        return -1
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 경계가 포함된 이진 탐색. 시간 **O(log n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    // 가운데 값을 비교하고 target이 들어갈 수 없는 절반을 버린다.
    int search(vector<int>& nums, int target) {
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                return mid;
            }
            if (nums[mid] < target) {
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
    // 가운데 값을 비교하고 target이 들어갈 수 없는 절반을 버린다.
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                return mid;
            }
            if (nums[mid] < target) {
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

## 52. Valid Palindrome (LeetCode 125)

**난이도** 하 (Easy) · **유형** 문자열 · 두 포인터

### 문제

영숫자만 남기고 대소문자를 구분하지 않았을 때 s가 회문인지 반환한다. 정제한 결과가 비어 있으면 회문으로 본다.

**제약 조건** 1 ≤ s.length ≤ 2 × 10⁵. 인쇄 가능한 ASCII 문자만 주어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19216-L19296) · [LeetCode 문제](https://leetcode.com/problems/valid-palindrome/)

### 예시

**예시 1**

```text
입력
s = "A man, a plan, a canal: Panama"

반환값
true
```

**예시 2**

```text
입력
s = "race a car"

반환값
false
```

**예시 3**

```text
입력
s = " "

반환값
true
```

### Python 보일러플레이트

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

두 포인터를 안쪽으로 움직이며 기호를 건너뛰고 소문자로 바꾼 글자를 비교한다.

풀이 1의 문자 수집을 join으로 정리했다. 풀이 2의 영숫자 검사 메서드는 클래스 메서드로 들여쓰기를 고쳤다.

#### 풀이 1. 정제한 문자열 뒤집기

시간 **O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19254-L19259)

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        # 정제한 문자열 뒤집기
        newStr = "".join(c.lower() for c in s if c.isalnum())
        return newStr == newStr[::-1] # 뒤집은거랑 같나 확인
```

#### 풀이 2. 양끝에서 영숫자 비교

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19264-L19279)

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        # 양끝에서 영숫자 비교
        l,r = 0, len(s)-1
        while l<r:
            while l<r and not self.alphaNum(s[l]):
                l+=1
            while l<r and not self.alphaNum(s[r]):
                r-=1
            if s[l].lower() != s[r].lower():
                return False
            l,r=l+1,r-1
        return True

    def alphaNum(self,c):
        return (ord('A') <= ord(c) <= ord('Z') or
                ord('a') <= ord(c) <= ord('z') or
                ord('0') <= ord(c) <= ord('9'))
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 양끝에서 영숫자 비교. 시간 **O(n)** · 추가 공간 **O(1)**.

풀이 2는 문자열 복사본 없이 양끝을 비교하므로 추가 공간을 줄인다.

#### C++

```cpp
#include <cctype>
#include <string>

using namespace std;

class Solution {
public:
    // 두 포인터를 안쪽으로 움직이며 기호를 건너뛰고 소문자로 바꾼 글자를 비교한다.
    bool isPalindrome(string s) {
        int left = 0;
        int right = static_cast<int>(s.size()) - 1;
        while (left < right) {
            while (left < right && !isalnum(static_cast<unsigned char>(s[left]))) {
                ++left;
            }
            while (left < right && !isalnum(static_cast<unsigned char>(s[right]))) {
                --right;
            }
            if (tolower(static_cast<unsigned char>(s[left])) != tolower(static_cast<unsigned char>(s[right]))) {
                return false;
            }
            ++left;
            --right;
        }
        return true;
    }
};
```

#### Java

```java
class Solution {
    // 두 포인터를 안쪽으로 움직이며 기호를 건너뛰고 소문자로 바꾼 글자를 비교한다.
    public boolean isPalindrome(String s) {
        int left = 0;
        int right = s.length() - 1;
        while (left < right) {
            while (left < right && !Character.isLetterOrDigit(s.charAt(left))) {
                ++left;
            }
            while (left < right && !Character.isLetterOrDigit(s.charAt(right))) {
                --right;
            }
            if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
                return false;
            }
            ++left;
            --right;
        }
        return true;
    }
}
```

[목차로 돌아가기](#목차)

## 53. Two Sum II - Input Array Is Sorted (LeetCode 167)

**난이도** 중 (Medium) · **유형** 정렬 배열 · 두 포인터

### 문제

비내림차순 배열 numbers에서 합이 target인 서로 다른 두 원소를 찾고, 두 위치를 1부터 세는 인덱스로 오름차순 반환한다.

**제약 조건** 2 ≤ numbers.length ≤ 3 × 10⁴, 값과 target은 −1,000~1,000. 정답은 하나이며 추가 공간은 상수여야 한다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L716-L799) · [LeetCode 문제](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

### 예시

**예시 1**

```text
입력
numbers = [2,7,11,15], target = 9

반환값
[1,2]
```

**예시 2**

```text
입력
numbers = [2,3,4], target = 6

반환값
[1,3]
```

**예시 3**

```text
입력
numbers = [-1,0], target = -1

반환값
[1,2]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def twoSum(self, numbers: List[int], target: int) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

합이 작으면 왼쪽, 크면 오른쪽 포인터를 안으로 옮긴다.

#### 풀이 1. 정렬 배열 양끝의 합 비교

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L767-L779)

```python
from typing import List


class Solution:
    def twoSum(self, numbers: List[int], target: int) -> List[int]:
        # 합이 작으면 왼쪽, 크면 오른쪽 포인터를 안으로 옮긴다.
        l, r = 0, len(numbers) - 1

        while l < r:
            curSum = numbers[l] + numbers[r]

            if curSum > target:
                r -= 1
            elif curSum < target:
                l += 1
            else:
                return [l + 1, r + 1]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 정렬 배열 양끝의 합 비교. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    // 합이 작으면 왼쪽, 크면 오른쪽 포인터를 안으로 옮긴다.
    vector<int> twoSum(vector<int>& numbers, int target) {
        int left = 0;
        int right = static_cast<int>(numbers.size()) - 1;
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            if (sum == target) {
                return {left + 1, right + 1};
            }
            if (sum < target) {
                ++left;
            } else {
                --right;
            }
        }
        return {};
    }
};
```

#### Java

```java
class Solution {
    // 합이 작으면 왼쪽, 크면 오른쪽 포인터를 안으로 옮긴다.
    public int[] twoSum(int[] numbers, int target) {
        int left = 0;
        int right = numbers.length - 1;
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            if (sum == target) {
                return new int[]{left + 1, right + 1};
            }
            if (sum < target) {
                ++left;
            } else {
                --right;
            }
        }
        return new int[0];
    }
}
```

[목차로 돌아가기](#목차)

## 54. Sort Colors (LeetCode 75)

**난이도** 중 (Medium) · **유형** 배열 · 제자리 분할

### 문제

0, 1, 2가 섞인 배열을 0, 1, 2 순으로 제자리 정렬한다.

**제약 조건** 1 ≤ nums.length ≤ 300. 라이브러리 정렬 함수를 사용하지 않는다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L230-L322) · [LeetCode 문제](https://leetcode.com/problems/sort-colors/)

### 예시

**예시 1**

```text
입력
nums = [2,0,2,1,1,0]

변경 후
[0,0,1,1,2,2]
```

**예시 2**

```text
입력
nums = [2,0,1]

변경 후
[0,1,2]
```

반환값 대신 변경된 nums를 확인한다.

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def sortColors(self, nums: List[int]) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

0은 왼쪽, 2는 오른쪽으로 보낸다. 오른쪽에서 가져온 값은 아직 검사하지 않았으므로 같은 위치를 다시 본다.

#### 풀이 1. 네덜란드 국기 분할

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L300-L321)

```python
from typing import List


class Solution:
    def sortColors(self, nums: List[int]) -> None:
        # 0은 왼쪽, 2는 오른쪽으로 보낸다. 오른쪽에서 가져온 값은 아직 검사하지 않았으므로 같은 위치를 다시 본다.
        """
        Do not return anything, modify nums in-place instead.
        """
        l,r = 0,len(nums)-1
        i = 0

        def swap(i,j):
            tmp = nums[i]
            nums[i] = nums[j]
            nums[j] = tmp

        while i<=r:
            if nums[i] == 0:
                swap(i,l)
                l += 1
            elif nums[i] == 2:
                swap(i,r)
                r -= 1
                i -= 1 # 이땐 고치면 안되니까 아래랑 상쇄되게
            i += 1
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 네덜란드 국기 분할. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 0은 왼쪽, 2는 오른쪽으로 보낸다. 오른쪽에서 가져온 값은 아직 검사하지 않았으므로 같은 위치를 다시 본다.
    void sortColors(vector<int>& nums) {
        int left = 0;
        int current = 0;
        int right = static_cast<int>(nums.size()) - 1;
        while (current <= right) {
            if (nums[current] == 0) {
                swap(nums[current], nums[left]);
                ++left;
                ++current;
            } else if (nums[current] == 2) {
                swap(nums[current], nums[right]);
                --right;
            } else {
                ++current;
            }
        }
    }
};
```

#### Java

```java
class Solution {
    // 0은 왼쪽, 2는 오른쪽으로 보낸다. 오른쪽에서 가져온 값은 아직 검사하지 않았으므로 같은 위치를 다시 본다.
    public void sortColors(int[] nums) {
        int left = 0;
        int current = 0;
        int right = nums.length - 1;
        while (current <= right) {
            if (nums[current] == 0) {
                swap(nums, current, left);
                ++left;
                ++current;
            } else if (nums[current] == 2) {
                swap(nums, current, right);
                --right;
            } else {
                ++current;
            }
        }
    }

    private void swap(int[] nums, int a, int b) {
        int saved = nums[a];
        nums[a] = nums[b];
        nums[b] = saved;
    }
}
```

[목차로 돌아가기](#목차)

## 55. Set Matrix Zeroes (LeetCode 73)

**난이도** 중 (Medium) · **유형** 행렬 · 제자리 표시

### 문제

입력 행렬에서 원래 0이 있던 모든 행과 열을 0으로 바꾼다. 행렬을 직접 수정한다.

**제약 조건** 1 ≤ m, n ≤ 200. 원소는 부호 있는 32비트 정수다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4419-L4515) · [LeetCode 문제](https://leetcode.com/problems/set-matrix-zeroes/)

### 예시

**예시 1**

```text
입력
matrix = [[1,1,1],[1,0,1],[1,1,1]]

변경 후
[[1,0,1],[0,0,0],[1,0,1]]
```

**예시 2**

```text
입력
matrix = [[0,1,2,0],[3,4,5,2],[1,3,1,5]]

변경 후
[[0,0,0,0],[0,4,5,0],[0,3,1,0]]
```

반환값 대신 변경된 matrix를 확인한다.

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def setZeroes(self, matrix: List[List[int]]) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

0인 칸의 행과 열을 가장자리에 표시한다. 내부를 먼저 갱신하고 첫 행과 열은 마지막에 처리한다.

내부 칸 순회의 for 문에 in을 보완하고 else 문의 누락된 콜론을 추가했다.

#### 풀이 1. 첫 행과 첫 열을 표시판으로 사용

시간 **O(mn)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4482-L4506)

```python
from typing import List


class Solution:
    def setZeroes(self, matrix: List[List[int]]) -> None:
        # 0인 칸의 행과 열을 가장자리에 표시한다. 내부를 먼저 갱신하고 첫 행과 열은 마지막에 처리한다.
        # O(1)
        ROWS,COLS = len(matrix), len(matrix[0])
        rowZero = False
        # determine which rows/cols need to be zero
        for r in range(ROWS):
            for c in range(COLS):
                if matrix[r][c] == 0:
                    matrix[0][c] = 0 # 컬럼 기록
                    # 로우 기록
                    if r > 0:
                        matrix[r][0] = 0
                    else:
                        rowZero = True
        # 첫번째는 특별처리
        for r in range(1,ROWS):
            for c in range(1,COLS):
                if matrix[0][c] == 0 or matrix[r][0] == 0:
                    matrix[r][c] = 0
        if matrix[0][0] == 0:
            for r in range(ROWS):
                matrix[r][0] = 0
        if rowZero:
            for c in range(COLS):
                matrix[0][c] = 0
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 첫 행과 첫 열을 표시판으로 사용. 시간 **O(mn)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    // 0인 칸의 행과 열을 가장자리에 표시한다. 내부를 먼저 갱신하고 첫 행과 열은 마지막에 처리한다.
    void setZeroes(vector<vector<int>>& matrix) {
        int rows = static_cast<int>(matrix.size());
        int cols = static_cast<int>(matrix[0].size());
        bool firstRowZero = false;
        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                if (matrix[r][c] == 0) {
                    matrix[0][c] = 0;
                    if (r == 0) {
                        firstRowZero = true;
                    } else {
                        matrix[r][0] = 0;
                    }
                }
            }
        }
        for (int r = 1; r < rows; ++r) {
            for (int c = 1; c < cols; ++c) {
                if (matrix[r][0] == 0 || matrix[0][c] == 0) {
                    matrix[r][c] = 0;
                }
            }
        }
        if (matrix[0][0] == 0) {
            for (int r = 0; r < rows; ++r) {
                matrix[r][0] = 0;
            }
        }
        if (firstRowZero) {
            for (int c = 0; c < cols; ++c) {
                matrix[0][c] = 0;
            }
        }
    }
};
```

#### Java

```java
class Solution {
    // 0인 칸의 행과 열을 가장자리에 표시한다. 내부를 먼저 갱신하고 첫 행과 열은 마지막에 처리한다.
    public void setZeroes(int[][] matrix) {
        int rows = matrix.length;
        int cols = matrix[0].length;
        boolean firstRowZero = false;
        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                if (matrix[r][c] == 0) {
                    matrix[0][c] = 0;
                    if (r == 0) {
                        firstRowZero = true;
                    } else {
                        matrix[r][0] = 0;
                    }
                }
            }
        }
        for (int r = 1; r < rows; ++r) {
            for (int c = 1; c < cols; ++c) {
                if (matrix[r][0] == 0 || matrix[0][c] == 0) {
                    matrix[r][c] = 0;
                }
            }
        }
        if (matrix[0][0] == 0) {
            for (int r = 0; r < rows; ++r) {
                matrix[r][0] = 0;
            }
        }
        if (firstRowZero) {
            for (int c = 0; c < cols; ++c) {
                matrix[0][c] = 0;
            }
        }
    }
}
```

[목차로 돌아가기](#목차)

## 56. Spiral Matrix (LeetCode 54)

**난이도** 중 (Medium) · **유형** 행렬 · 경계 순회

### 문제

행렬의 모든 원소를 왼쪽 위부터 시계 방향 나선 순서로 반환한다.

**제약 조건** 1 ≤ m, n ≤ 10, −100 ≤ matrix[i][j] ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4803-L4873) · [LeetCode 문제](https://leetcode.com/problems/spiral-matrix/)

### 예시

**예시 1**

```text
입력
matrix = [[1,2,3],[4,5,6],[7,8,9]]

반환값
[1,2,3,6,9,8,7,4,5]
```

**예시 2**

```text
입력
matrix = [[1,2,3,4],[5,6,7,8],[9,10,11,12]]

반환값
[1,2,3,4,8,12,11,10,9,5,6,7]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def spiralOrder(self, matrix: List[List[int]]) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

위, 오른쪽, 아래, 왼쪽 순으로 아직 읽지 않은 경계를 순회한다.

누락된 콜론을 추가했고, 왼쪽 열을 아래에서 위로 읽도록 반복 범위를 고쳤다.

#### 풀이 1. 네 경계를 안쪽으로 좁히기

시간 **O(mn)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4838-L4863)

```python
from typing import List


class Solution:
    def spiralOrder(self, matrix: List[List[int]]) -> List[int]:
        # 위, 오른쪽, 아래, 왼쪽 순으로 아직 읽지 않은 경계를 순회한다.
        res = []
        # right, bottom 은 하나 나감
        left,right = 0, len(matrix[0])
        top,bottom = 0, len(matrix)
        while left < right and top < bottom:
            # get every i in the top row
            for i in range(left, right):
                res.append(matrix[top][i])
            top += 1
            # get every i in the right col
            for i in range(top, bottom):
                res.append(matrix[i][right-1])
            right -= 1
            # row 나 col 이 하나인 행렬을 걸러낸다
            if not (left < right and top < bottom):
                break
            # get every i in the bottom row
            for i in range(right-1, left-1, -1):
                res.append(matrix[bottom-1][i])
            bottom -= 1
            # get every i in left col
            for i in range(bottom-1, top-1, -1):
                res.append(matrix[i][left])
            left += 1
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 네 경계를 안쪽으로 좁히기. 시간 **O(mn)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    // 위, 오른쪽, 아래, 왼쪽 순으로 아직 읽지 않은 경계를 순회한다.
    vector<int> spiralOrder(vector<vector<int>>& matrix) {
        vector<int> result;
        int top = 0;
        int bottom = static_cast<int>(matrix.size());
        int left = 0;
        int right = static_cast<int>(matrix[0].size());
        while (top < bottom && left < right) {
            for (int col = left; col < right; ++col) {
                result.push_back(matrix[top][col]);
            }
            ++top;
            for (int row = top; row < bottom; ++row) {
                result.push_back(matrix[row][right - 1]);
            }
            --right;
            if (top >= bottom || left >= right) {
                break;
            }
            for (int col = right - 1; col >= left; --col) {
                result.push_back(matrix[bottom - 1][col]);
            }
            --bottom;
            for (int row = bottom - 1; row >= top; --row) {
                result.push_back(matrix[row][left]);
            }
            ++left;
        }
        return result;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 위, 오른쪽, 아래, 왼쪽 순으로 아직 읽지 않은 경계를 순회한다.
    public List<Integer> spiralOrder(int[][] matrix) {
        List<Integer> result = new ArrayList<>();
        int top = 0;
        int bottom = matrix.length;
        int left = 0;
        int right = matrix[0].length;
        while (top < bottom && left < right) {
            for (int col = left; col < right; ++col) {
                result.add(matrix[top][col]);
            }
            ++top;
            for (int row = top; row < bottom; ++row) {
                result.add(matrix[row][right - 1]);
            }
            --right;
            if (top >= bottom || left >= right) {
                break;
            }
            for (int col = right - 1; col >= left; --col) {
                result.add(matrix[bottom - 1][col]);
            }
            --bottom;
            for (int row = bottom - 1; row >= top; --row) {
                result.add(matrix[row][left]);
            }
            ++left;
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 57. Rotate Image (LeetCode 48)

**난이도** 중 (Medium) · **유형** 행렬 · 제자리 회전

### 문제

정사각형 행렬을 시계 방향으로 90도 회전한다.

**제약 조건** 1 ≤ n ≤ 20, −1,000 ≤ matrix[i][j] ≤ 1,000. 별도의 행렬을 만들지 않는다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5315-L5392) · [LeetCode 문제](https://leetcode.com/problems/rotate-image/)

### 예시

**예시 1**

```text
입력
matrix = [[1,2,3],[4,5,6],[7,8,9]]

변경 후
[[7,4,1],[8,5,2],[9,6,3]]
```

**예시 2**

```text
입력
matrix = [[5,1,9,11],[2,4,8,10],[13,3,6,7],[15,14,12,16]]

변경 후
[[15,13,2,5],[14,3,4,1],[12,6,8,9],[16,7,10,11]]
```

반환값 대신 회전된 matrix를 확인한다.

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def rotate(self, matrix: List[List[int]]) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

바깥 테두리에서 안쪽으로 이동하며 서로 대응하는 네 칸의 값을 한 번에 돌린다.

오른쪽 아래 칸에 값을 대입하는 연산자를 복구했다.

#### 풀이 1. 테두리별 네 칸 교환

시간 **O(n²)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5361-L5382)

```python
from typing import List


class Solution:
    def rotate(self, matrix: List[List[int]]) -> None:
        # 바깥 테두리에서 안쪽으로 이동하며 서로 대응하는 네 칸의 값을 한 번에 돌린다.
        """
        Do not return anything, modify matrix in-place instead.
        """
        l,r = 0, len(matrix)-1

        while l<r:
            for i in range(r-l):
                t,b = l,r # 정사각형이니 똑같다
                # i 는 offset. 더하고 빼는건 한번 그려보면 편하다.
                # save the top left
                topLeft = matrix[t][l+i]
                # move bottom left into top left
                matrix[t][l+i] = matrix[b-i][l]
                # move bottom right into bottom left
                matrix[b-i][l] = matrix[b][r-i]
                # move top right into bottom right
                matrix[b][r-i] = matrix[t+i][r]
                # move top left into top right
                matrix[t+i][r] = topLeft
            r-=1
            l+=1
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 테두리별 네 칸 교환. 시간 **O(n²)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    // 바깥 테두리에서 안쪽으로 이동하며 서로 대응하는 네 칸의 값을 한 번에 돌린다.
    void rotate(vector<vector<int>>& matrix) {
        int left = 0;
        int right = static_cast<int>(matrix.size()) - 1;
        while (left < right) {
            int top = left;
            int bottom = right;
            for (int offset = 0; offset < right - left; ++offset) {
                int saved = matrix[top][left + offset];
                matrix[top][left + offset] = matrix[bottom - offset][left];
                matrix[bottom - offset][left] = matrix[bottom][right - offset];
                matrix[bottom][right - offset] = matrix[top + offset][right];
                matrix[top + offset][right] = saved;
            }
            ++left;
            --right;
        }
    }
};
```

#### Java

```java
class Solution {
    // 바깥 테두리에서 안쪽으로 이동하며 서로 대응하는 네 칸의 값을 한 번에 돌린다.
    public void rotate(int[][] matrix) {
        int left = 0;
        int right = matrix.length - 1;
        while (left < right) {
            int top = left;
            int bottom = right;
            for (int offset = 0; offset < right - left; ++offset) {
                int saved = matrix[top][left + offset];
                matrix[top][left + offset] = matrix[bottom - offset][left];
                matrix[bottom - offset][left] = matrix[bottom][right - offset];
                matrix[bottom][right - offset] = matrix[top + offset][right];
                matrix[top + offset][right] = saved;
            }
            ++left;
            --right;
        }
    }
}
```

[목차로 돌아가기](#목차)

## 58. Find Minimum in Rotated Sorted Array (LeetCode 153)

**난이도** 중 (Medium) · **유형** 이진 탐색 · 회전 배열

### 문제

서로 다른 수를 오름차순으로 정렬한 뒤 회전한 배열의 최솟값을 반환한다.

**제약 조건** 1 ≤ nums.length ≤ 5,000, −5,000 ≤ nums[i] ≤ 5,000. 회전 횟수는 1~n이며 O(log n) 시간이 요구된다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L24145-L24227) · [LeetCode 문제](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)

### 예시

**예시 1**

```text
입력
nums = [3,4,5,1,2]

반환값
1
```

**예시 2**

```text
입력
nums = [4,5,6,7,0,1,2]

반환값
0
```

**예시 3**

```text
입력
nums = [11,13,15,17]

반환값
11
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def findMin(self, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

정렬된 구간의 최소는 첫 값이다. 가운데 원소도 후보에 넣고 회전점이 남아 있는 쪽을 탐색한다.

#### 풀이 1. 정렬된 구간을 판별하는 이진 탐색

시간 **O(log n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L24206-L24218)

```python
from typing import List


class Solution:
    def findMin(self, nums: List[int]) -> int:
        # 정렬된 구간의 최소는 첫 값이다. 가운데 원소도 후보에 넣고 회전점이 남아 있는 쪽을 탐색한다.
        res = nums[0]
        l,r = 0,len(nums)-1
        while l<=r:
            if nums[l] < nums[r]: # 이미 정렬
                return min(res,nums[l])
            m = l+(r-l)//2
            res = min(res,nums[m])
            if nums[m]>=nums[l]: # 왼쪽 파트
                l = m+1
            else:
                r = m-1
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 정렬된 구간을 판별하는 이진 탐색. 시간 **O(log n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 정렬된 구간의 최소는 첫 값이다. 가운데 원소도 후보에 넣고 회전점이 남아 있는 쪽을 탐색한다.
    int findMin(vector<int>& nums) {
        int best = nums[0];
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;
        while (left <= right) {
            if (nums[left] < nums[right]) {
                return min(best, nums[left]);
            }
            int mid = left + (right - left) / 2;
            best = min(best, nums[mid]);
            if (nums[mid] >= nums[left]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return best;
    }
};
```

#### Java

```java
class Solution {
    // 정렬된 구간의 최소는 첫 값이다. 가운데 원소도 후보에 넣고 회전점이 남아 있는 쪽을 탐색한다.
    public int findMin(int[] nums) {
        int best = nums[0];
        int left = 0;
        int right = nums.length - 1;
        while (left <= right) {
            if (nums[left] < nums[right]) {
                return Math.min(best, nums[left]);
            }
            int mid = left + (right - left) / 2;
            best = Math.min(best, nums[mid]);
            if (nums[mid] >= nums[left]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 59. Koko Eating Bananas (LeetCode 875)

**난이도** 중 (Medium) · **유형** 이진 탐색 · 매개변수 탐색

### 문제

한 시간에 더미 하나에서 최대 k개의 바나나를 먹는다. h시간 안에 모든 더미를 비울 수 있는 최소 정수 속도 k를 반환한다.

**제약 조건** 1 ≤ piles.length ≤ 10⁴, piles.length ≤ h ≤ 10⁹, 1 ≤ piles[i] ≤ 10⁹.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L10293-L10362) · [LeetCode 문제](https://leetcode.com/problems/koko-eating-bananas/)

### 예시

**예시 1**

```text
입력
piles = [3,6,7,11], h = 8

반환값
4
```

**예시 2**

```text
입력
piles = [30,11,23,4,20], h = 5

반환값
30
```

**예시 3**

```text
입력
piles = [30,11,23,4,20], h = 6

반환값
23
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def minEatingSpeed(self, piles: List[int], h: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

속도별 소요 시간은 각 더미 크기를 속도로 나눈 몫의 올림을 합한 값이다. 가능 여부의 경계를 찾는다.

시간 계산의 올림을 정수 나눗셈으로 표현하고 else 문의 콜론을 복구했다.

#### 풀이 1. 먹는 속도에 대한 이진 탐색

시간 **O(n log M), M은 가장 큰 더미** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L10341-L10354)

```python
from typing import List


class Solution:
    def minEatingSpeed(self, piles: List[int], h: int) -> int:
        # 속도별 소요 시간은 각 더미 크기를 속도로 나눈 몫의 올림을 합한 값이다. 가능 여부의 경계를 찾는다.
        l,r = 1, max(piles)
        res = r
        while (l<=r):
            k = l+(r-l)//2
            hours = 0
            for p in piles:
                hours += (p + k - 1) // k # 끝까지 먹으려면 올림해야한다
            if hours <= h:
                res = min(res,k)
                r = k-1
            else:
                l = k+1
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 먹는 속도에 대한 이진 탐색. 시간 **O(n log M), M은 가장 큰 더미** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 속도별 소요 시간은 각 더미 크기를 속도로 나눈 몫의 올림을 합한 값이다. 가능 여부의 경계를 찾는다.
    int minEatingSpeed(vector<int>& piles, int h) {
        int left = 1;
        int right = *max_element(piles.begin(), piles.end());
        int answer = right;
        while (left <= right) {
            int speed = left + (right - left) / 2;
            long long hours = 0;
            for (int pile : piles) {
                hours += 1 + (pile - 1) / speed;
            }
            if (hours <= h) {
                answer = speed;
                right = speed - 1;
            } else {
                left = speed + 1;
            }
        }
        return answer;
    }
};
```

#### Java

```java
class Solution {
    // 속도별 소요 시간은 각 더미 크기를 속도로 나눈 몫의 올림을 합한 값이다. 가능 여부의 경계를 찾는다.
    public int minEatingSpeed(int[] piles, int h) {
        int left = 1;
        int right = 1;
        for (int pile : piles) {
            right = Math.max(right, pile);
        }
        int answer = right;
        while (left <= right) {
            int speed = left + (right - left) / 2;
            long hours = 0;
            for (int pile : piles) {
                hours += 1 + (pile - 1) / speed;
            }
            if (hours <= h) {
                answer = speed;
                right = speed - 1;
            } else {
                left = speed + 1;
            }
        }
        return answer;
    }
}
```

[목차로 돌아가기](#목차)

## 60. Longest Repeating Character Replacement (LeetCode 424)

**난이도** 중 (Medium) · **유형** 문자열 · 슬라이딩 윈도우

### 문제

대문자 문자열 s의 문자 최대 k개를 다른 대문자로 바꿔서, 같은 문자로 이루어진 가장 긴 연속 구간의 길이를 반환한다.

**제약 조건** 1 ≤ s.length ≤ 10⁵, 0 ≤ k ≤ s.length.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11368-L11456) · [LeetCode 문제](https://leetcode.com/problems/longest-repeating-character-replacement/)

### 예시

**예시 1**

```text
입력
s = "ABAB", k = 2

반환값
4
```

**예시 2**

```text
입력
s = "AABABBA", k = 1

반환값
4
```

### Python 보일러플레이트

```python
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

창에서 가장 자주 나온 문자를 제외한 나머지가 교체 대상이다. 탐색 중 최대 빈도를 낮추지 않고 최장 길이를 구한다.

두 풀이의 빈도표 인덱스 괄호와 풀이 2의 초기 최대 빈도를 보완했다.

#### 풀이 1. 창을 줄일 때 최대 빈도 재계산

시간 **O(26n)** · 추가 공간 **O(26)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11418-L11433)

```python
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        # 창을 줄일 때 최대 빈도 재계산
        count={}
        res=0
        l=0
        for r in range(len(s)):
            count[s[r]] = 1+count.get(s[r],0)
            # 윈도우 축소
            while (r-l+1)-max(count.values()) > k:
                count[s[l]] -= 1
                l += 1
            res = max(res,r-l+1)
        return res
```

#### 풀이 2. 누적 최대 빈도만 갱신

시간 **O(n)** · 추가 공간 **O(26)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11434-L11446)

```python
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        # 누적 최대 빈도만 갱신
        count={}
        res=0
        maxf = 0
        l=0
        for r in range(len(s)):
            count[s[r]] = 1+count.get(s[r],0)
            maxf = max(maxf,count[s[r]])
            # 윈도우 축소
            while (r-l+1)-maxf > k:
                count[s[l]] -= 1
                l += 1
            res = max(res,r-l+1)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 누적 최대 빈도만 갱신. 시간 **O(n)** · 추가 공간 **O(26)**.

풀이 2는 창을 한 칸 줄일 때마다 문자 26개의 최댓값을 다시 계산하는 비용을 줄인다.

#### C++

```cpp
#include <algorithm>
#include <string>

using namespace std;

class Solution {
public:
    // 창에서 가장 자주 나온 문자를 제외한 나머지가 교체 대상이다. 탐색 중 최대 빈도를 낮추지 않고 최장 길이를 구한다.
    int characterReplacement(string s, int k) {
        int count[26]{};
        int left = 0;
        int best = 0;
        int highest = 0;
        for (int right = 0; right < static_cast<int>(s.size()); ++right) {
            int added = s[right] - 'A';
            highest = max(highest, ++count[added]);
            while (right - left + 1 - highest > k) {
                --count[s[left] - 'A'];
                ++left;
            }
            best = max(best, right - left + 1);
        }
        return best;
    }
};
```

#### Java

```java
class Solution {
    // 창에서 가장 자주 나온 문자를 제외한 나머지가 교체 대상이다. 탐색 중 최대 빈도를 낮추지 않고 최장 길이를 구한다.
    public int characterReplacement(String s, int k) {
        int[] count = new int[26];
        int left = 0;
        int best = 0;
        int highest = 0;
        for (int right = 0; right < s.length(); ++right) {
            int added = s.charAt(right) - 'A';
            highest = Math.max(highest, ++count[added]);
            while (right - left + 1 - highest > k) {
                --count[s.charAt(left) - 'A'];
                ++left;
            }
            best = Math.max(best, right - left + 1);
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 61. Permutation in String (LeetCode 567)

**난이도** 중 (Medium) · **유형** 문자열 · 고정 길이 슬라이딩 윈도우

### 문제

s2의 연속 부분 문자열 중 s1의 문자를 재배열한 것과 같은 문자열이 있는지 판별한다.

**제약 조건** 1 ≤ s1.length, s2.length ≤ 10⁴. 영문 소문자만 주어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L21000-L21140) · [LeetCode 문제](https://leetcode.com/problems/permutation-in-string/)

### 예시

**예시 1**

```text
입력
s1 = "ab", s2 = "eidbaooo"

반환값
true
```

**예시 2**

```text
입력
s1 = "ab", s2 = "eidboaoo"

반환값
false
```

### Python 보일러플레이트

```python
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

길이가 s1과 같은 창에서 새 문자와 제거 문자에 해당하는 빈도만 갱신한다.

빈도가 일치하는 문자 수 변수의 표기를 통일했다.

#### 풀이 1. 일치하는 문자 빈도 항목 수

시간 **O(m + n)** · 추가 공간 **O(1), 소문자 26개**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L21079-L21106)

```python
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        # 길이가 s1과 같은 창에서 새 문자와 제거 문자에 해당하는 빈도만 갱신한다.
        if len(s1)>len(s2):
            return False
        s1Count,s2Count = [0]*26,[0]*26
        for i in range(len(s1)):
            s1Count[ord(s1[i])-ord('a')] += 1
            s2Count[ord(s2[i])-ord('a')] += 1
        matches = 0
        for i in range(26):
            matches += 1 if s1Count[i]==s2Count[i] else 0
        l=0
        for r in range(len(s1),len(s2)):
            if matches == 26:
                return True
            index = ord(s2[r])-ord('a')
            s2Count[index] += 1
            if s1Count[index] == s2Count[index]:
                matches += 1
            elif s1Count[index]+1 == s2Count[index]:
                matches -= 1
            index = ord(s2[l])-ord('a')
            s2Count[index] -= 1
            if s1Count[index] == s2Count[index]:
                matches += 1
            elif s1Count[index]-1 == s2Count[index]:
                matches -= 1
            l+=1
        return matches==26
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 일치하는 문자 빈도 항목 수. 시간 **O(m + n)** · 추가 공간 **O(1), 소문자 26개**.

#### C++

```cpp
#include <string>

using namespace std;

class Solution {
public:
    // 길이가 s1과 같은 창에서 새 문자와 제거 문자에 해당하는 빈도만 갱신한다.
    bool checkInclusion(string s1, string s2) {
        int width = static_cast<int>(s1.size());
        int length = static_cast<int>(s2.size());
        if (width > length) {
            return false;
        }
        int target[26]{}, window[26]{};
        for (int i = 0; i < width; ++i) {
            ++target[s1[i] - 'a'];
            ++window[s2[i] - 'a'];
        }
        int matches = 0;
        for (int i = 0; i < 26; ++i) {
            matches += target[i] == window[i] ? 1 : 0;
        }
        for (int right = width; right < length; ++right) {
            if (matches == 26) {
                return true;
            }
            int added = s2[right] - 'a';
            matches -= target[added] == window[added] ? 1 : 0;
            ++window[added];
            matches += target[added] == window[added] ? 1 : 0;

            int removed = s2[right - width] - 'a';
            matches -= target[removed] == window[removed] ? 1 : 0;
            --window[removed];
            matches += target[removed] == window[removed] ? 1 : 0;
        }
        return matches == 26;
    }
};
```

#### Java

```java
class Solution {
    // 길이가 s1과 같은 창에서 새 문자와 제거 문자에 해당하는 빈도만 갱신한다.
    public boolean checkInclusion(String s1, String s2) {
        int width = s1.length();
        int length = s2.length();
        if (width > length) {
            return false;
        }
        int[] target = new int[26], window = new int[26];
        for (int i = 0; i < width; ++i) {
            ++target[s1.charAt(i) - 'a'];
            ++window[s2.charAt(i) - 'a'];
        }
        int matches = 0;
        for (int i = 0; i < 26; ++i) {
            matches += target[i] == window[i] ? 1 : 0;
        }
        for (int right = width; right < length; ++right) {
            if (matches == 26) {
                return true;
            }
            int added = s2.charAt(right) - 'a';
            matches -= target[added] == window[added] ? 1 : 0;
            ++window[added];
            matches += target[added] == window[added] ? 1 : 0;

            int removed = s2.charAt(right - width) - 'a';
            matches -= target[removed] == window[removed] ? 1 : 0;
            --window[removed];
            matches += target[removed] == window[removed] ? 1 : 0;
        }
        return matches == 26;
    }
}
```

[목차로 돌아가기](#목차)

## 62. Minimum Size Subarray Sum (LeetCode 209)

**난이도** 중 (Medium) · **유형** 배열 · 가변 길이 슬라이딩 윈도우

### 문제

양의 정수 배열에서 합이 target 이상인 가장 짧은 연속 부분 배열 길이를 반환한다. 없으면 0을 반환한다.

**제약 조건** 1 ≤ target ≤ 10⁹, 1 ≤ nums.length, nums[i] ≤ 10⁵.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L23141-L23222) · [LeetCode 문제](https://leetcode.com/problems/minimum-size-subarray-sum/)

### 예시

**예시 1**

```text
입력
target = 7, nums = [2,3,1,2,4,3]

반환값
2
```

**예시 2**

```text
입력
target = 4, nums = [1,4,4]

반환값
1
```

**예시 3**

```text
입력
target = 11, nums = [1,1,1,1,1,1,1,1]

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def minSubArrayLen(self, target: int, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

오른쪽으로 확장해 합을 충족한 뒤 왼쪽을 줄일 수 있는 동안 최솟값을 갱신한다.

#### 풀이 1. 합을 유지하며 창 축소

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L23182-L23192)

```python
from typing import List


class Solution:
    def minSubArrayLen(self, target: int, nums: List[int]) -> int:
        # 오른쪽으로 확장해 합을 충족한 뒤 왼쪽을 줄일 수 있는 동안 최솟값을 갱신한다.
        l,total = 0,0
        res = float("inf")
        for r in range(len(nums)):
            total += nums[r]
            while total >= target:
                res = min(res,r-l+1)
                total-=nums[l]
                l+=1
            r+=1
        return 0 if res == float("inf") else res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 합을 유지하며 창 축소. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 오른쪽으로 확장해 합을 충족한 뒤 왼쪽을 줄일 수 있는 동안 최솟값을 갱신한다.
    int minSubArrayLen(int target, vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        int best = n + 1;
        int left = 0;
        long long total = 0;
        for (int right = 0; right < n; ++right) {
            total += nums[right];
            while (total >= target) {
                best = min(best, right - left + 1);
                total -= nums[left++];
            }
        }
        return best == n + 1 ? 0 : best;
    }
};
```

#### Java

```java
class Solution {
    // 오른쪽으로 확장해 합을 충족한 뒤 왼쪽을 줄일 수 있는 동안 최솟값을 갱신한다.
    public int minSubArrayLen(int target, int[] nums) {
        int n = nums.length;
        int best = n + 1;
        int left = 0;
        long total = 0;
        for (int right = 0; right < n; ++right) {
            total += nums[right];
            while (total >= target) {
                best = Math.min(best, right - left + 1);
                total -= nums[left++];
            }
        }
        return best == n + 1 ? 0 : best;
    }
}
```

[목차로 돌아가기](#목차)

## 63. Find All Anagrams in a String (LeetCode 438)

**난이도** 중 (Medium) · **유형** 문자열 · 슬라이딩 윈도우 · 빈도표

### 문제

문자열 s에서 p의 애너그램이 시작하는 모든 인덱스를 반환한다.

**제약 조건** 1 ≤ s.length, p.length ≤ 3 × 10⁴. 두 문자열은 영문 소문자다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L20419-L20506) · [LeetCode 문제](https://leetcode.com/problems/find-all-anagrams-in-a-string/)

### 예시

**예시 1**

```text
입력
s = "cbaebabacd", p = "abc"

반환값
[0,6]
```

**예시 2**

```text
입력
s = "abab", p = "ab"

반환값
[0,1,2]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

p와 같은 길이의 창을 움직이며 빈도를 비교하고 일치하는 창의 시작점을 모은다.

문자열 길이를 계산하는 괄호를 복구했다.

#### 풀이 1. 고정 길이 창의 빈도표 비교

시간 **O(n + m), 알파벳 크기 고정** · 추가 공간 **O(1), 소문자 26개**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L20455-L20472)

```python
from typing import List


class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
        # p와 같은 길이의 창을 움직이며 빈도를 비교하고 일치하는 창의 시작점을 모은다.
        if len(p)>len(s):
            return []
        pCount,sCount = {},{}
        for i in range(len(p)):
            pCount[p[i]] = 1+pCount.get(p[i],0)
            sCount[s[i]] = 1+sCount.get(s[i],0)
        res = [0] if sCount == pCount else []
        l = 0
        for r in range(len(p), len(s)):
            sCount[s[r]] = 1+sCount.get(s[r],0)
            sCount[s[l]] -= 1
            if sCount[s[l]] == 0:
                sCount.pop(s[l])
            l+=1
            if sCount == pCount:
                res.append(l)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 고정 길이 창의 빈도표 비교. 시간 **O(n + m), 알파벳 크기 고정** · 추가 공간 **O(1), 소문자 26개**.

#### C++

```cpp
#include <array>
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // p와 같은 길이의 창을 움직이며 빈도를 비교하고 일치하는 창의 시작점을 모은다.
    vector<int> findAnagrams(string s, string p) {
        vector<int> result;
        int width = static_cast<int>(p.size());
        int length = static_cast<int>(s.size());
        if (width > length) {
            return result;
        }
        array<int, 26> target{}, window{};
        for (int i = 0; i < width; ++i) {
            ++target[p[i] - 'a'];
            ++window[s[i] - 'a'];
        }
        if (target == window) {
            result.push_back(0);
        }
        for (int right = width; right < length; ++right) {
            ++window[s[right] - 'a'];
            --window[s[right - width] - 'a'];
            if (target == window) {
                result.push_back(right - width + 1);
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
    // p와 같은 길이의 창을 움직이며 빈도를 비교하고 일치하는 창의 시작점을 모은다.
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> result = new ArrayList<>();
        int width = p.length();
        int length = s.length();
        if (width > length) {
            return result;
        }
        int[] target = new int[26], window = new int[26];
        for (int i = 0; i < width; ++i) {
            ++target[p.charAt(i) - 'a'];
            ++window[s.charAt(i) - 'a'];
        }
        if (Arrays.equals(target, window)) {
            result.add(0);
        }
        for (int right = width; right < length; ++right) {
            ++window[s.charAt(right) - 'a'];
            --window[s.charAt(right - width) - 'a'];
            if (Arrays.equals(target, window)) {
                result.add(right - width + 1);
            }
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 64. Add Two Numbers (LeetCode 2)

**난이도** 중 (Medium) · **유형** 연결 리스트 · 자리 올림

### 문제

두 연결 리스트에 한 자리씩 역순으로 저장된 음이 아닌 정수를 더한다. 합도 같은 방식의 연결 리스트로 반환한다.

**제약 조건** 각 리스트는 1~100개 노드이고 숫자는 0~9다. 수 0을 제외하고 선행 0은 없다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2121-L2199) · [LeetCode 문제](https://leetcode.com/problems/add-two-numbers/)

### 예시

**예시 1**

```text
입력
l1 = [2,4,3], l2 = [5,6,4]

반환값
[7,0,8]
```

**예시 2**

```text
입력
l1 = [0], l2 = [0]

반환값
[0]
```

**예시 3**

```text
입력
l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]

반환값
[8,9,9,9,0,0,0,1]
```

### Python 보일러플레이트

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def addTwoNumbers(self, l1: ListNode, l2: ListNode) -> ListNode:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

두 노드 값과 이전 자리 올림을 더하고, 일의 자리를 결과에 붙인다. 마지막 자리 올림까지 처리한다.

#### 풀이 1. 더미 머리와 자리 올림

시간 **O(max(m, n))** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2162-L2180)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def addTwoNumbers(self, l1: ListNode, l2: ListNode) -> ListNode:
        # 두 노드 값과 이전 자리 올림을 더하고, 일의 자리를 결과에 붙인다. 마지막 자리 올림까지 처리한다.
        dummy = ListNode()
        cur = dummy
        carry = 0
        # 두 숫자는 물론이고 캐리만 남는 경우도 고려해야 한다
        while l1 or l2 or carry:
            v1 = l1.val if l1 else 0
            v2 = l2.val if l2 else 0
            # new digit
            val = v1+v2+carry
            # deal with carry
            carry = val//10
            val = val%10
            cur.next = ListNode(val)
            # update ptrs
            cur = cur.next
            l1 = l1.next if l1 else None
            l2 = l2.next if l2 else None
        return dummy.next
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 더미 머리와 자리 올림. 시간 **O(max(m, n))** · 추가 공간 **O(1)**.

#### C++

```cpp
// ListNode는 채점 환경이 제공한다.
class Solution {
public:
    // 두 노드 값과 이전 자리 올림을 더하고, 일의 자리를 결과에 붙인다. 마지막 자리 올림까지 처리한다.
    ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
        ListNode dummy;
        ListNode* current = &dummy;
        int carry = 0;
        while (l1 || l2 || carry) {
            int digit = carry;
            if (l1) {
                digit += l1->val;
                l1 = l1->next;
            }
            if (l2) {
                digit += l2->val;
                l2 = l2->next;
            }
            carry = digit / 10;
            current->next = new ListNode(digit % 10);
            current = current->next;
        }
        return dummy.next;
    }
};
```

#### Java

```java
// ListNode는 채점 환경이 제공한다.
class Solution {
    // 두 노드 값과 이전 자리 올림을 더하고, 일의 자리를 결과에 붙인다. 마지막 자리 올림까지 처리한다.
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode();
        ListNode current = dummy;
        int carry = 0;
        while (l1 != null || l2 != null || carry != 0) {
            int digit = carry;
            if (l1 != null) {
                digit += l1.val;
                l1 = l1.next;
            }
            if (l2 != null) {
                digit += l2.val;
                l2 = l2.next;
            }
            carry = digit / 10;
            current.next = new ListNode(digit % 10);
            current = current.next;
        }
        return dummy.next;
    }
}
```

[목차로 돌아가기](#목차)

## 65. Merge k Sorted Lists (LeetCode 23)

**난이도** 상 (Hard) · **유형** 연결 리스트 · 분할 정복

### 문제

오름차순으로 정렬된 연결 리스트 k개를 하나의 정렬된 리스트로 병합한다.

**제약 조건** 0 ≤ k ≤ 10⁴, 리스트 길이는 각각 0~500, 전체 노드는 최대 10⁴개다. 값은 −10⁴~10⁴다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1601-L1933) · [LeetCode 문제](https://leetcode.com/problems/merge-k-sorted-lists/)

### 예시

**예시 1**

```text
입력
lists = [[1,4,5],[1,3,4],[2,6]]

반환값
[1,1,2,3,4,4,5,6]
```

**예시 2**

```text
입력
lists = []

반환값
[]
```

**예시 3**

```text
입력
lists = [[]]

반환값
[]
```

### Python 보일러플레이트

```python
from typing import List


class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def mergeKLists(self, lists: List[ListNode]) -> ListNode:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

서로 이웃한 두 리스트를 병합해 리스트 수를 절반씩 줄인다.

병합 결과 배열 변수명, 비교문의 콜론, helper의 else 들여쓰기를 고쳤다. 원문의 두 함수는 한 풀이를 구성한다.

#### 풀이 1. 라운드별로 두 리스트씩 병합

시간 **O(k + N log(k + 1)), N은 전체 노드 수** · 추가 공간 **O(k)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1651-L1683)

```python
from typing import List


class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def mergeKLists(self, lists: List[ListNode]) -> ListNode:
        # 서로 이웃한 두 리스트를 병합해 리스트 수를 절반씩 줄인다.
        if not lists or len(lists) == 0:
            return None

        # 하나만 남을 때까지 두개씩 머지
        while len(lists) > 1:
            merged = []

            for i in range(0, len(lists), 2):
                l1 = lists[i]
                # 벗어나지 않게
                l2 = lists[i+1] if (i+1) < len(lists) else None
                merged.append(self.mergeList(l1,l2))
            lists = merged
        return lists[0]

    def mergeList(self, l1, l2):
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

**선택한 Python 풀이 1** · 라운드별로 두 리스트씩 병합. 시간 **O(k + N log(k + 1)), N은 전체 노드 수** · 추가 공간 **O(k)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

// ListNode는 채점 환경이 제공한다.
class Solution {
public:
    // 서로 이웃한 두 리스트를 병합해 리스트 수를 절반씩 줄인다.
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        vector<ListNode*> round = lists;
        while (round.size() > 1) {
            vector<ListNode*> merged;
            int size = static_cast<int>(round.size());
            for (int i = 0; i < size; i += 2) {
                ListNode* right = i + 1 < size ? round[i + 1] : nullptr;
                merged.push_back(merge(round[i], right));
            }
            round.swap(merged);
        }
        return round.empty() ? nullptr : round.front();
    }

private:
    ListNode* merge(ListNode* a, ListNode* b) {
        ListNode dummy;
        ListNode* tail = &dummy;
        while (a && b) {
            if (a->val < b->val) {
                tail->next = a;
                a = a->next;
            } else {
                tail->next = b;
                b = b->next;
            }
            tail = tail->next;
        }
        tail->next = a ? a : b;
        return dummy.next;
    }
};
```

#### Java

```java
// ListNode는 채점 환경이 제공한다.
class Solution {
    // 서로 이웃한 두 리스트를 병합해 리스트 수를 절반씩 줄인다.
    public ListNode mergeKLists(ListNode[] lists) {
        ListNode[] round = lists.clone();
        while (round.length > 1) {
            ListNode[] merged = new ListNode[(round.length + 1) / 2];
            int size = round.length;
            for (int i = 0; i < size; i += 2) {
                ListNode right = i + 1 < size ? round[i + 1] : null;
                merged[i / 2] = merge(round[i], right);
            }
            round = merged;
        }
        return round.length == 0 ? null : round[0];
    }

    private ListNode merge(ListNode a, ListNode b) {
        ListNode dummy = new ListNode();
        ListNode tail = dummy;
        while (a != null && b != null) {
            if (a.val < b.val) {
                tail.next = a;
                a = a.next;
            } else {
                tail.next = b;
                b = b.next;
            }
            tail = tail.next;
        }
        tail.next = a != null ? a : b;
        return dummy.next;
    }
}
```

[목차로 돌아가기](#목차)

## 66. Palindrome Linked List (LeetCode 234)

**난이도** 하 (Easy) · **유형** 연결 리스트 · 두 포인터 · 역순

### 문제

단일 연결 리스트를 앞에서 읽은 값과 뒤에서 읽은 값이 같은지 판별한다.

**제약 조건** 노드는 1~10⁵개이며 값은 0~9다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2025-L2120) · [LeetCode 문제](https://leetcode.com/problems/palindrome-linked-list/)

### 예시

**예시 1**

```text
입력
head = [1,2,2,1]

반환값
true
```

**예시 2**

```text
입력
head = [1,2]

반환값
false
```

### Python 보일러플레이트

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def isPalindrome(self, head: ListNode) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

중간까지 이동한 뒤 후반부의 링크를 뒤집어 앞과 뒤 값을 순서대로 비교한다.

풀이 2에서 빠른 포인터의 종료 조건을 수정했다. 뒤집은 후반부를 비교한 뒤 링크를 복원한다.

#### 풀이 1. 값을 배열에 모아 비교

시간 **O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2057-L2070)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def isPalindrome(self, head: ListNode) -> bool:
        # 값을 배열에 모아 비교
        nums = []
        # 배열로 만들기
        while head:
            nums.append(head.val)
            head = head.next
        # 배열 탐색
        l,r = 0, len(nums)-1
        while l <= r:
            if nums[l] != nums[r]:
                return False
            l += 1
            r -= 1
        return True
```

#### 풀이 2. 느린·빠른 포인터와 후반부 반전

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L2078-L2102)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def isPalindrome(self, head: ListNode) -> bool:
        # 느린·빠른 포인터와 후반부 반전
        if not head or not head.next:
            return True

        slow = fast = head
        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next

        def reverse(node):
            previous = None
            while node:
                next_node = node.next
                node.next = previous
                previous, node = node, next_node
            return previous

        reversed_half = reverse(slow.next)
        left, right = head, reversed_half
        same = True
        while right:
            if left.val != right.val:
                same = False
                break
            left, right = left.next, right.next

        # 두 번째 절반을 다시 뒤집어 원래 리스트를 복원한다.
        slow.next = reverse(reversed_half)
        return same
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 느린·빠른 포인터와 후반부 반전. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
// ListNode는 채점 환경이 제공한다.
class Solution {
public:
    // 중간까지 이동한 뒤 후반부의 링크를 뒤집어 앞과 뒤 값을 순서대로 비교한다.
    bool isPalindrome(ListNode* head) {
        if (!head || !head->next) {
            return true;
        }
        ListNode* slow = head;
        ListNode* fast = head;
        while (fast->next && fast->next->next) {
            slow = slow->next;
            fast = fast->next->next;
        }
        ListNode* reversed = reverse(slow->next);
        ListNode* left = head;
        ListNode* right = reversed;
        bool same = true;
        while (right) {
            if (left->val != right->val) {
                same = false;
                break;
            }
            left = left->next;
            right = right->next;
        }
        // 판별이 끝났으므로 원래 링크를 복원한다.
        slow->next = reverse(reversed);
        return same;
    }

private:
    ListNode* reverse(ListNode* node) {
        ListNode* previous = nullptr;
        while (node) {
            ListNode* next = node->next;
            node->next = previous;
            previous = node;
            node = next;
        }
        return previous;
    }
};
```

#### Java

```java
// ListNode는 채점 환경이 제공한다.
class Solution {
    // 중간까지 이동한 뒤 후반부의 링크를 뒤집어 앞과 뒤 값을 순서대로 비교한다.
    public boolean isPalindrome(ListNode head) {
        if (head == null || head.next == null) {
            return true;
        }
        ListNode slow = head;
        ListNode fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        ListNode reversed = reverse(slow.next);
        ListNode left = head;
        ListNode right = reversed;
        boolean same = true;
        while (right != null) {
            if (left.val != right.val) {
                same = false;
                break;
            }
            left = left.next;
            right = right.next;
        }
        // 판별이 끝났으므로 원래 링크를 복원한다.
        slow.next = reverse(reversed);
        return same;
    }

    private ListNode reverse(ListNode node) {
        ListNode previous = null;
        while (node != null) {
            ListNode next = node.next;
            node.next = previous;
            previous = node;
            node = next;
        }
        return previous;
    }
}
```

[목차로 돌아가기](#목차)

## 67. Reorder List (LeetCode 143)

**난이도** 중 (Medium) · **유형** 연결 리스트 · 두 포인터

### 문제

L0 → L1 → … → Ln인 리스트를 L0 → Ln → L1 → Ln−1 → … 순으로 재배열한다. 노드 값 자체는 바꾸지 않는다.

**제약 조건** 노드 1~5 × 10⁴개, 값 1~1,000. 변경 결과는 입력 리스트에 반영한다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14580-L14657) · [LeetCode 문제](https://leetcode.com/problems/reorder-list/)

### 예시

**예시 1**

```text
입력
head = [1,2,3,4]

변경 후
[1,4,2,3]
```

**예시 2**

```text
입력
head = [1,2,3,4,5]

변경 후
[1,5,2,4,3]
```

반환값 대신 head부터 이어진 리스트를 읽는다.

### Python 보일러플레이트

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def reorderList(self, head: ListNode) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

리스트를 반으로 나누고 뒤쪽 절반을 뒤집은 다음 앞쪽 절반과 한 노드씩 번갈아 잇는다.

#### 풀이 1. 분할·반전·교대 병합

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14619-L14637)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


class Solution:
    def reorderList(self, head: ListNode) -> None:
        # 리스트를 반으로 나누고 뒤쪽 절반을 뒤집은 다음 앞쪽 절반과 한 노드씩 번갈아 잇는다.
        slow,fast = head,head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        second = slow.next
        prev = slow.next = None # 리스트 반 나누기
        while second: # 순서 뒤집기
            tmp = second.next
            second.next = prev
            prev = second
            second = tmp
        # merge two halfs
        first,second = head,prev #prev 는 뒤집어진 리스트의 헤드
        while second:
            tmp1,tmp2 = first.next,second.next
            first.next = second
            second.next = tmp1
            first,second = tmp1,tmp2
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 분할·반전·교대 병합. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
// ListNode는 채점 환경이 제공한다.
class Solution {
public:
    // 리스트를 반으로 나누고 뒤쪽 절반을 뒤집은 다음 앞쪽 절반과 한 노드씩 번갈아 잇는다.
    void reorderList(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head->next;
        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;
        }
        ListNode* second = slow->next;
        slow->next = nullptr;
        ListNode* previous = nullptr;
        while (second) {
            ListNode* next = second->next;
            second->next = previous;
            previous = second;
            second = next;
        }
        ListNode* first = head;
        second = previous;
        while (second) {
            ListNode* nextFirst = first->next;
            ListNode* nextSecond = second->next;
            first->next = second;
            second->next = nextFirst;
            first = nextFirst;
            second = nextSecond;
        }
    }
};
```

#### Java

```java
// ListNode는 채점 환경이 제공한다.
class Solution {
    // 리스트를 반으로 나누고 뒤쪽 절반을 뒤집은 다음 앞쪽 절반과 한 노드씩 번갈아 잇는다.
    public void reorderList(ListNode head) {
        ListNode slow = head;
        ListNode fast = head.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        ListNode second = slow.next;
        slow.next = null;
        ListNode previous = null;
        while (second != null) {
            ListNode next = second.next;
            second.next = previous;
            previous = second;
            second = next;
        }
        ListNode first = head;
        second = previous;
        while (second != null) {
            ListNode nextFirst = first.next;
            ListNode nextSecond = second.next;
            first.next = second;
            second.next = nextFirst;
            first = nextFirst;
            second = nextSecond;
        }
    }
}
```

[목차로 돌아가기](#목차)

## 68. Diameter of Binary Tree (LeetCode 543)

**난이도** 하 (Easy) · **유형** 이진 트리 · 후위 DFS

### 문제

이진 트리에서 두 노드 사이의 최장 경로가 지나는 간선 수를 구한다. 경로는 루트를 거치지 않아도 된다.

**제약 조건** 노드 1~10⁴개, −100 ≤ Node.val ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6826-L6919) · [LeetCode 문제](https://leetcode.com/problems/diameter-of-binary-tree/)

### 예시

**예시 1**

```text
입력
root = [1,2,3,4,5]

반환값
3
```

**예시 2**

```text
입력
root = [1,2]

반환값
1
```

### Python 보일러플레이트

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def diameterOfBinaryTree(self, root: TreeNode) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

각 노드 위치에서 두 자식 쪽 높이를 합해 후보 지름을 만들고 부모에는 한쪽 높이만 넘긴다.

위키에 같은 문제가 다시 등장하므로 두 높이 정의를 쓰는 코드 모두를 실었다. 깊은 트리의 재귀 한도를 보완했다.

#### 풀이 1. 빈 서브트리 높이를 −1로 두는 DFS

시간 **O(n)** · 추가 공간 **O(h)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6869-L6881)

```python
from sys import getrecursionlimit, setrecursionlimit


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def diameterOfBinaryTree(self, root: TreeNode) -> int:
        # 빈 서브트리 높이를 −1로 두는 DFS
        setrecursionlimit(max(getrecursionlimit(), 10128))
        res = [0]
        # height 를 계산한다
        def dfs(root):
            # 널 트리는 -1 리턴하게 한다
            if not root:
                return -1
            left = dfs(root.left)
            right = dfs(root.right)
            res[0] = max(res[0], 2+left+right)
            return 1+max(left,right)
        dfs(root)
        return res[0]
```

#### 풀이 2. 빈 서브트리 높이를 0으로 두는 DFS

시간 **O(n)** · 추가 공간 **O(h)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L56497-L56514)

```python
from typing import Optional
from sys import getrecursionlimit, setrecursionlimit


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def diameterOfBinaryTree(self, root: Optional[TreeNode]) -> int:
        # 빈 서브트리 높이를 0으로 두는 DFS
        setrecursionlimit(max(getrecursionlimit(), 10128))
        res = 0 # self.res 로 멤버로 선언해도 된다

        # Returns height
        def dfs(curr):
            if not curr:
                return 0

            left = dfs(curr.left)
            right = dfs(curr.right)

            nonlocal res
            res = max(res, left+right)
            return max(left,right)+1

        dfs(root)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 빈 서브트리 높이를 0으로 두는 DFS. 시간 **O(n)** · 추가 공간 **O(h)**.

두 풀이의 복잡도는 같다. 빈 트리의 높이를 0으로 두는 풀이 2를 옮겼다. Java는 깊은 트리에 대응하도록 후위 순회를 명시적인 스택으로 수행한다.

#### C++

```cpp
#include <algorithm>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    // 각 노드 위치에서 두 자식 쪽 높이를 합해 후보 지름을 만들고 부모에는 한쪽 높이만 넘긴다.
    int diameterOfBinaryTree(TreeNode* root) {
        int best = 0;
        height(root, best);
        return best;
    }

private:
    int height(TreeNode* node, int& best) {
        if (!node) {
            return 0;
        }
        int left = height(node->left, best);
        int right = height(node->right, best);
        best = max(best, left + right);
        return 1 + max(left, right);
    }
};
```

#### Java

```java
import java.util.*;

// TreeNode는 채점 환경이 제공한다.
class Solution {
    // 각 노드 위치에서 두 자식 쪽 높이를 합해 후보 지름을 만들고 부모에는 한쪽 높이만 넘긴다.
    public int diameterOfBinaryTree(TreeNode root) {
        if (root == null) {
            return 0;
        }
        class Frame {
            final TreeNode node;
            int stage;
            int left;
            Frame(TreeNode node) {
                this.node = node;
            }
        }
        Deque<Frame> path = new ArrayDeque<>();
        path.push(new Frame(root));
        int best = 0;
        int height = 0;
        while (!path.isEmpty()) {
            Frame f = path.peek();
            if (f.stage == 0) {
                f.stage = 1;
                if (f.node.left != null) {
                    path.push(new Frame(f.node.left));
                }
            } else if (f.stage == 1) {
                f.left = f.node.left == null ? 0 : height;
                f.stage = 2;
                if (f.node.right != null) {
                    path.push(new Frame(f.node.right));
                }
            } else {
                int right = f.node.right == null ? 0 : height;
                best = Math.max(best, f.left + right);
                height = 1 + Math.max(f.left, right);
                path.pop();
            }
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 69. Balanced Binary Tree (LeetCode 110)

**난이도** 하 (Easy) · **유형** 이진 트리 · 후위 DFS

### 문제

이진 트리가 높이 균형을 이루는지 판별한다. 모든 노드에서 왼쪽과 오른쪽 서브트리 높이의 차이가 1 이하여야 한다.

**제약 조건** 노드 0~5,000개, −10⁴ ≤ Node.val ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16657-L16731) · [LeetCode 문제](https://leetcode.com/problems/balanced-binary-tree/)

### 예시

**예시 1**

```text
입력
root = [3,9,20,null,null,15,7]

반환값
true
```

**예시 2**

```text
입력
root = [1,2,2,3,3,null,null,4,4]

반환값
false
```

**예시 3**

```text
입력
root = []

반환값
true
```

### Python 보일러플레이트

```python
from typing import Optional


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def isBalanced(self, root: Optional[TreeNode]) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

왼쪽과 오른쪽의 결과를 받아 현재 노드의 높이와 균형 여부를 계산한다.

자식 결과에서 높이만 꺼내 계산하도록 수정했고, 깊은 트리의 재귀 한도를 확보했다.

#### 풀이 1. 높이와 균형 여부를 함께 집계

시간 **O(n)** · 추가 공간 **O(h), h는 트리 높이**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16702-L16710)

```python
from typing import Optional
from sys import getrecursionlimit, setrecursionlimit


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def isBalanced(self, root: Optional[TreeNode]) -> bool:
        # 왼쪽과 오른쪽의 결과를 받아 현재 노드의 높이와 균형 여부를 계산한다.
        setrecursionlimit(max(getrecursionlimit(), 5128))
        def dfs(root):
            if not root: #빈 트리도 밸런스드
                return [True,0]
            left,right = dfs(root.left),dfs(root.right)
            # 차이가 1이고 지금까지 한번도 False 가 리턴된 적이 없어야 한다
            balanced = left[0] and right[0] and abs(left[1] - right[1]) <= 1
            return [balanced,1+max(left[1], right[1])]
        return dfs(root)[0]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 높이와 균형 여부를 함께 집계. 시간 **O(n)** · 추가 공간 **O(h), h는 트리 높이**.

Java는 자식 높이를 후위 순서로 구하는 과정을 명시적인 스택으로 구현했다.

#### C++

```cpp
#include <algorithm>
#include <cstdlib>
#include <utility>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    // 왼쪽과 오른쪽의 결과를 받아 현재 노드의 높이와 균형 여부를 계산한다.
    bool isBalanced(TreeNode* root) {
        return check(root).first;
    }

private:
    pair<bool, int> check(TreeNode* node) {
        if (!node) {
            return {true, 0};
        }
        auto [leftOk, leftHeight] = check(node->left);
        auto [rightOk, rightHeight] = check(node->right);
        bool balanced = leftOk && rightOk && abs(leftHeight - rightHeight) <= 1;
        return {balanced, 1 + max(leftHeight, rightHeight)};
    }
};
```

#### Java

```java
import java.util.*;

// TreeNode는 채점 환경이 제공한다.
class Solution {
    // 왼쪽과 오른쪽의 결과를 받아 현재 노드의 높이와 균형 여부를 계산한다.
    public boolean isBalanced(TreeNode root) {
        if (root == null) {
            return true;
        }
        class Frame {
            final TreeNode node;
            int stage;
            int left;
            Frame(TreeNode node) {
                this.node = node;
            }
        }
        Deque<Frame> path = new ArrayDeque<>();
        path.push(new Frame(root));
        int height = 0;
        while (!path.isEmpty()) {
            Frame f = path.peek();
            if (f.stage == 0) {
                f.stage = 1;
                if (f.node.left != null) {
                    path.push(new Frame(f.node.left));
                }
            } else if (f.stage == 1) {
                f.left = f.node.left == null ? 0 : height;
                f.stage = 2;
                if (f.node.right != null) {
                    path.push(new Frame(f.node.right));
                }
            } else {
                int right = f.node.right == null ? 0 : height;
                if (Math.abs(f.left - right) > 1) {
                    return false;
                }
                height = 1 + Math.max(f.left, right);
                path.pop();
            }
        }
        return true;
    }
}
```

[목차로 돌아가기](#목차)

## 70. Binary Tree Right Side View (LeetCode 199)

**난이도** 중 (Medium) · **유형** 이진 트리 · BFS

### 문제

이진 트리를 오른쪽에서 바라볼 때 보이는 노드 값을 위부터 반환한다.

**제약 조건** 노드 0~100개, −100 ≤ Node.val ≤ 100.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5860-L5952) · [LeetCode 문제](https://leetcode.com/problems/binary-tree-right-side-view/)

### 예시

**예시 1**

```text
입력
root = [1,2,3,null,5,null,4]

반환값
[1,3,4]
```

**예시 2**

```text
입력
root = [1,null,3]

반환값
[1,3]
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
    def rightSideView(self, root: TreeNode) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

왼쪽 자식부터 큐에 넣어 각 레벨에서 마지막으로 나온 노드를 기록한다.

#### 풀이 1. 레벨별 마지막 노드 선택

시간 **O(n)** · 추가 공간 **O(w), w는 최대 레벨 너비**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5896-L5912)

```python
from typing import List
import collections


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def rightSideView(self, root: TreeNode) -> List[int]:
        # 왼쪽 자식부터 큐에 넣어 각 레벨에서 마지막으로 나온 노드를 기록한다.
        res = []
        q = collections.deque([root])

        while q:
            rightSide = None
            qLen = len(q)

            for i in range(qLen):
                node = q.popleft()
                if node:
                    rightSide = node
                    q.append(node.left)
                    q.append(node.right)
            if rightSide:
                res.append(rightSide.val)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 레벨별 마지막 노드 선택. 시간 **O(n)** · 추가 공간 **O(w), w는 최대 레벨 너비**.

#### C++

```cpp
#include <queue>
#include <vector>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    // 왼쪽 자식부터 큐에 넣어 각 레벨에서 마지막으로 나온 노드를 기록한다.
    vector<int> rightSideView(TreeNode* root) {
        vector<int> result;
        if (!root) {
            return result;
        }
        queue<TreeNode*> pending;
        pending.push(root);
        while (!pending.empty()) {
            int count = static_cast<int>(pending.size());
            for (int i = 0; i < count; ++i) {
                TreeNode* node = pending.front();
                pending.pop();
                if (i == count - 1) {
                    result.push_back(node->val);
                }
                if (node->left) {
                    pending.push(node->left);
                }
                if (node->right) {
                    pending.push(node->right);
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

// TreeNode는 채점 환경이 제공한다.
class Solution {
    // 왼쪽 자식부터 큐에 넣어 각 레벨에서 마지막으로 나온 노드를 기록한다.
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) {
            return result;
        }
        Deque<TreeNode> pending = new ArrayDeque<>();
        pending.addLast(root);
        while (!pending.isEmpty()) {
            int count = pending.size();
            for (int i = 0; i < count; ++i) {
                TreeNode node = pending.removeFirst();
                if (i == count - 1) {
                    result.add(node.val);
                }
                if (node.left != null) {
                    pending.addLast(node.left);
                }
                if (node.right != null) {
                    pending.addLast(node.right);
                }
            }
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 71. Construct Binary Tree from Preorder and Inorder Traversal (LeetCode 105)

**난이도** 중 (Medium) · **유형** 이진 트리 · 재귀 · 분할 정복

### 문제

같은 이진 트리에서 얻은 전위·중위 순회 배열이 주어질 때 그 트리를 재구성해 루트를 반환한다.

**제약 조건** 길이 1~3,000, 값 −3,000~3,000. 노드 값은 유일하며 두 순회는 유효하다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7803-L7873) · [LeetCode 문제](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)

### 예시

**예시 1**

```text
입력
preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]

반환값
[3,9,20,null,null,15,7]
```

**예시 2**

```text
입력
preorder = [-1], inorder = [-1]

반환값
[-1]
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
    def buildTree(self, preorder: List[int], inorder: List[int]) -> TreeNode:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

전위 순회 첫 값을 루트로 삼고 중위 순회에서 루트 위치를 기준으로 두 자식 구간을 분할한다.

전위 순회 매개변수 이름을 맞추고 최악의 편향 트리에 맞춰 재귀 한도를 확보했다. C++·Java는 같은 선형 검색·구간 분할을 인덱스 범위로 표현한다.

#### 풀이 1. 전위 첫 원소로 중위 배열 분할

시간 **최악 O(n²)** · 추가 공간 **Python 최악 O(n²), C++·Java O(h)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7843-L7851)

```python
from typing import List
from sys import getrecursionlimit, setrecursionlimit


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def buildTree(self, preorder: List[int], inorder: List[int]) -> TreeNode:
        # 전위 순회 첫 값을 루트로 삼고 중위 순회에서 루트 위치를 기준으로 두 자식 구간을 분할한다.
        setrecursionlimit(max(getrecursionlimit(), 3128))
        if not preorder or not inorder:
            return None

        root = TreeNode(preorder[0])
        mid = inorder.index(preorder[0]) # 루트 찾기
        root.left = self.buildTree(preorder[1:mid+1], inorder[:mid])
        root.right = self.buildTree(preorder[mid+1:], inorder[mid+1:])
        return root
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 전위 첫 원소로 중위 배열 분할. 시간 **최악 O(n²)** · 추가 공간 **Python 최악 O(n²), C++·Java O(h)**.

Java는 분할할 범위와 자식의 위치를 명시적인 스택에 기록한다.

#### C++

```cpp
#include <vector>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    // 전위 순회 첫 값을 루트로 삼고 중위 순회에서 루트 위치를 기준으로 두 자식 구간을 분할한다.
    TreeNode* buildTree(vector<int>& preorder, vector<int>& inorder) {
        return build(preorder, inorder, 0, 0, static_cast<int>(inorder.size()));
    }

private:
    TreeNode* build(const vector<int>& preorder, const vector<int>& inorder, int first, int left, int right) {
        if (left >= right) {
            return nullptr;
        }
        int value = preorder[first];
        int mid = left;
        while (inorder[mid] != value) {
            ++mid;
        }
        TreeNode* node = new TreeNode(value);
        node->left = build(preorder, inorder, first + 1, left, mid);
        node->right = build(preorder, inorder, first + 1 + mid - left, mid + 1, right);
        return node;
    }
};
```

#### Java

```java
import java.util.*;

// TreeNode는 채점 환경이 제공한다.
class Solution {
    // 전위 순회 첫 값을 루트로 삼고 중위 순회에서 루트 위치를 기준으로 두 자식 구간을 분할한다.
    public TreeNode buildTree(int[] preorder, int[] inorder) {
        record Task(TreeNode parent, boolean leftChild, int first, int left, int right) {}
        Deque<Task> pending = new ArrayDeque<>();
        pending.push(new Task(null, false, 0, 0, inorder.length));
        TreeNode root = null;
        while (!pending.isEmpty()) {
            Task task = pending.pop();
            int value = preorder[task.first()];
            int mid = task.left();
            while (inorder[mid] != value) {
                ++mid;
            }
            TreeNode node = new TreeNode(value);
            if (task.parent() == null) {
                root = node;
            } else if (task.leftChild()) {
                task.parent().left = node;
            } else {
                task.parent().right = node;
            }
            if (mid + 1 < task.right()) {
                int rightFirst = task.first() + 1 + mid - task.left();
                pending.push(new Task(node, false, rightFirst, mid + 1, task.right()));
            }
            if (task.left() < mid) {
                pending.push(new Task(node, true, task.first() + 1, task.left(), mid));
            }
        }
        return root;
    }
}
```

[목차로 돌아가기](#목차)

## 72. Binary Tree Maximum Path Sum (LeetCode 124)

**난이도** 상 (Hard) · **유형** 이진 트리 · 후위 DFS · 동적 계획법

### 문제

트리에서 하나 이상의 노드를 같은 노드의 재방문 없이 연결하는 경로 중 노드 값 합이 가장 큰 값을 구한다.

**제약 조건** 노드 1~3 × 10⁴개, −1,000 ≤ Node.val ≤ 1,000.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12140-L12241) · [LeetCode 문제](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

### 예시

**예시 1**

```text
입력
root = [1,2,3]

반환값
6
```

**예시 2**

```text
입력
root = [-10,9,20,null,null,15,7]

반환값
42
```

### Python 보일러플레이트

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def maxPathSum(self, root: TreeNode) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

자식의 음수 기여를 버린 뒤 양쪽을 이은 경로로 답을 갱신한다. 부모에 전달할 때는 한쪽만 선택한다.

깊은 트리의 재귀 한도를 확보했다. C++·Java는 같은 후위 DP를 명시적인 스택으로 수행한다.

#### 풀이 1. 양쪽 경로로 최댓값과 한쪽 경로 계산

시간 **O(n)** · 추가 공간 **O(h), h는 트리 높이**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L12186-L12202)

```python
from sys import getrecursionlimit, setrecursionlimit


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def maxPathSum(self, root: TreeNode) -> int:
        # 자식의 음수 기여를 버린 뒤 양쪽을 이은 경로로 답을 갱신한다. 부모에 전달할 때는 한쪽만 선택한다.
        setrecursionlimit(max(getrecursionlimit(), 30128))
        res = [root.val]
        # return max path sum without split
        def dfs(root):
            if not root:
                return 0
            leftMax = dfs(root.left)
            rightMax = dfs(root.right)
            # compute max path sum with split
            leftMax = max(leftMax,0) # 음수면 아예 포함 안시킨다
            rightMax = max(rightMax,0)
            #compute max path with split
            res[0] = max(res[0], root.val + leftMax + rightMax)
            #나뉘지 않은 것을 리턴
            return root.val+max(leftMax,rightMax)
        dfs(root)
        return res[0]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 양쪽 경로로 최댓값과 한쪽 경로 계산. 시간 **O(n)** · 추가 공간 **O(h), h는 트리 높이**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

// TreeNode는 채점 환경이 제공한다.
class Solution {
public:
    // 자식의 음수 기여를 버린 뒤 양쪽을 이은 경로로 답을 갱신한다. 부모에 전달할 때는 한쪽만 선택한다.
    int maxPathSum(TreeNode* root) {
        struct Frame {
            TreeNode* node;
            int stage = 0;
            int left = 0;
        };
        vector<Frame> path{{root}};
        int best = root->val;
        int returned = 0;
        while (!path.empty()) {
            Frame& frame = path.back();
            if (frame.stage == 0) {
                frame.stage = 1;
                if (frame.node->left) {
                    path.push_back({frame.node->left});
                }
            } else if (frame.stage == 1) {
                frame.left = frame.node->left ? max(0, returned) : 0;
                frame.stage = 2;
                if (frame.node->right) {
                    path.push_back({frame.node->right});
                }
            } else {
                int right = frame.node->right ? max(0, returned) : 0;
                best = max(best, frame.node->val + frame.left + right);
                returned = frame.node->val + max(frame.left, right);
                path.pop_back();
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
    // 자식의 음수 기여를 버린 뒤 양쪽을 이은 경로로 답을 갱신한다. 부모에 전달할 때는 한쪽만 선택한다.
    public int maxPathSum(TreeNode root) {
        class Frame {
            final TreeNode node;
            int stage = 0;
            int left = 0;
            Frame(TreeNode node) {
                this.node = node;
            }
        }
        Deque<Frame> path = new ArrayDeque<>();
        path.push(new Frame(root));
        int best = root.val;
        int returned = 0;
        while (!path.isEmpty()) {
            Frame frame = path.peek();
            if (frame.stage == 0) {
                frame.stage = 1;
                if (frame.node.left != null) {
                    path.push(new Frame(frame.node.left));
                }
            } else if (frame.stage == 1) {
                frame.left = frame.node.left == null ? 0 : Math.max(0, returned);
                frame.stage = 2;
                if (frame.node.right != null) {
                    path.push(new Frame(frame.node.right));
                }
            } else {
                int right = frame.node.right == null ? 0 : Math.max(0, returned);
                best = Math.max(best, frame.node.val + frame.left + right);
                returned = frame.node.val + Math.max(frame.left, right);
                path.pop();
            }
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 73. Course Schedule II (LeetCode 210)

**난이도** 중 (Medium) · **유형** 유향 그래프 · 위상 정렬 · DFS

### 문제

prerequisites의 [a, b]가 a보다 먼저 b를 수강해야 한다는 뜻이다. 과목을 하나씩 모두 수강하는 유효한 순서를 반환한다. 순서가 불가능하면 빈 배열이다.

**제약 조건** 1 ≤ numCourses ≤ 2,000. 과목 번호는 0부터 시작하며 선수 관계는 중복되지 않는다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4621-L4802) · [LeetCode 문제](https://leetcode.com/problems/course-schedule-ii/)

### 예시

**예시 1**

```text
입력
numCourses = 2, prerequisites = [[1,0]]

반환값
[0,1]
```

**예시 2**

```text
입력
numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]

반환값
[0,2,1,3]
```

**예시 3**

```text
입력
numCourses = 1, prerequisites = []

반환값
[0]
```

조건을 만족하는 다른 순서도 정답이다.

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def findOrder(self, numCourses: int, prerequisites: List[List[int]]) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

선수 과목을 먼저 모두 확인한 뒤 현재 과목을 결과에 넣는다. 현재 경로의 노드를 다시 만나면 사이클이다.

append 호출과 방문 상태 이름을 고치고 긴 선수 과목 사슬에 맞춰 재귀 한도를 확보했다.

#### 풀이 1. DFS 완료 순서로 위상 정렬

시간 **O(V + E)** · 추가 공간 **O(V + E)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4679-L4711)

```python
from typing import List
from sys import getrecursionlimit, setrecursionlimit


class Solution:
    def findOrder(self, numCourses: int, prerequisites: List[List[int]]) -> List[int]:
        # 선수 과목을 먼저 모두 확인한 뒤 현재 과목을 결과에 넣는다. 현재 경로의 노드를 다시 만나면 사이클이다.
        setrecursionlimit(max(getrecursionlimit(), 2128))
        # build adjacency list of prereqs
        prereq = {c:[] for c in range(numCourses)}
        for crs, pre in prerequisites: # 코스, 선행
            prereq[crs].append(pre)
        # a course has 3 possible states:
        # visited: crs has been added to output
        # visiting: crs not added to output, but added to cycle
        # unvisited: crs not added to output or cycle
        output = []
        visit,cycle = set(),set()
        def dfs(crs):
            # 사이클에 있으면 바로 실패
            if crs in cycle:
                return False
            # 이미 방문했으면 패스
            if crs in visit:
                return True

            cycle.add(crs)
            for pre in prereq[crs]:
                if dfs(pre) == False: # 사이클 확인
                    return False
                # 아니면 계속 진행
            cycle.remove(crs) # 해결된거니 사이클에서 제거
            visit.add(crs)
            output.append(crs)
            return True

        for c in range(numCourses):
            if dfs(c) == False: # 사이클 발견
                return []
        return output
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · DFS 완료 순서로 위상 정렬. 시간 **O(V + E)** · 추가 공간 **O(V + E)**.

#### C++

```cpp
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    // 선수 과목을 먼저 모두 확인한 뒤 현재 과목을 결과에 넣는다. 현재 경로의 노드를 다시 만나면 사이클이다.
    vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> required(numCourses);
        for (const auto& edge : prerequisites) {
            required[edge[0]].push_back(edge[1]);
        }
        vector<int> state(numCourses), result;
        for (int course = 0; course < numCourses; ++course) {
            if (state[course] != 0) {
                continue;
            }
            vector<pair<int, int>> path{{course, 0}};
            state[course] = 1;
            while (!path.empty()) {
                auto& [current, nextIndex] = path.back();
                if (nextIndex == static_cast<int>(required[current].size())) {
                    state[current] = 2;
                    result.push_back(current);
                    path.pop_back();
                    continue;
                }
                int next = required[current][nextIndex++];
                if (state[next] == 1) {
                    return {};
                }
                if (state[next] == 0) {
                    state[next] = 1;
                    path.push_back({next, 0});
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
    // 선수 과목을 먼저 모두 확인한 뒤 현재 과목을 결과에 넣는다. 현재 경로의 노드를 다시 만나면 사이클이다.
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<List<Integer>> required = new ArrayList<>();
        for (int i = 0; i < numCourses; ++i) {
            required.add(new ArrayList<>());
        }
        for (int[] edge : prerequisites) {
            required.get(edge[0]).add(edge[1]);
        }
        int[] state = new int[numCourses], result = new int[numCourses];
        int written = 0;
        for (int course = 0; course < numCourses; ++course) {
            if (state[course] != 0) {
                continue;
            }
            Deque<int[]> path = new ArrayDeque<>();
            path.push(new int[]{course, 0});
            state[course] = 1;
            while (!path.isEmpty()) {
                int[] frame = path.peek();
                int current = frame[0];
                if (frame[1] == required.get(current).size()) {
                    state[current] = 2;
                    result[written++] = current;
                    path.pop();
                    continue;
                }
                int next = required.get(current).get(frame[1]++);
                if (state[next] == 1) {
                    return new int[0];
                }
                if (state[next] == 0) {
                    state[next] = 1;
                    path.push(new int[]{next, 0});
                }
            }
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 74. Pacific Atlantic Water Flow (LeetCode 417)

**난이도** 중 (Medium) · **유형** 격자 · 역방향 DFS

### 문제

물은 같은 높이 또는 더 낮은 인접 칸으로 흐른다. 위·왼쪽은 태평양, 아래·오른쪽은 대서양일 때 두 바다에 모두 물을 보낼 수 있는 칸 좌표를 반환한다.

**제약 조건** 1 ≤ m, n ≤ 200, 0 ≤ heights[i][j] ≤ 10⁵. 이동은 상하좌우로 한다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11524-L11609) · [LeetCode 문제](https://leetcode.com/problems/pacific-atlantic-water-flow/)

### 예시

**예시 1**

```text
입력
heights = [[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]

반환값
[[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]
```

**예시 2**

```text
입력
heights = [[2,1],[1,2]]

반환값
[[0,0],[0,1],[1,0],[1,1]]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def pacificAtlantic(self, heights: List[List[int]]) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

각 바다에서 같거나 더 높은 칸으로 거슬러 올라간 뒤 두 방문 집합의 교집합을 구한다.

열 경계 변수와 해안 DFS 호출의 괄호를 고쳤다. Python의 재귀 한도를 확보했고 C++·Java는 명시적 스택으로 같은 역방향 DFS를 수행한다.

#### 풀이 1. 양쪽 바다에서 역방향 탐색

시간 **O(mn)** · 추가 공간 **O(mn)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11569-L11600)

```python
from typing import List
from sys import getrecursionlimit, setrecursionlimit


class Solution:
    def pacificAtlantic(self, heights: List[List[int]]) -> List[List[int]]:
        # 각 바다에서 같거나 더 높은 칸으로 거슬러 올라간 뒤 두 방문 집합의 교집합을 구한다.
        setrecursionlimit(max(getrecursionlimit(), 40128))
        ROWS,COLS = len(heights),len(heights[0])
        pac,atl = set(),set()

        def dfs(r,c,visit,prevHeight):
            if ((r,c) in visit
                or (r<0 or c <0 or r >= ROWS or c >= COLS)
                or heights[r][c] < prevHeight):
                return
            visit.add((r,c))
            dfs(r+1,c,visit,heights[r][c])
            dfs(r-1,c,visit,heights[r][c])
            dfs(r,c+1,visit,heights[r][c])
            dfs(r,c-1,visit,heights[r][c])

        for c in range(COLS):
            # 첫번째 줄. 태평양쪽
            dfs(0,c,pac,heights[0][c]) # 움직일 수 있는지 여부를 알아야 하기 때문
            # 마지막 줄. 대서양쪽
            dfs(ROWS-1,c,atl,heights[ROWS-1][c])
        for r in range(ROWS):
            # 첫번째 열. 태평양쪽
            dfs(r,0,pac,heights[r][0])
            # 마지막 열. 대서양쪽
            dfs(r,COLS-1,atl,heights[r][COLS-1])
        # 이제 둘의 교집합을 구한다
        res = []
        for r in range(ROWS):
            for c in range(COLS):
                if (r,c) in pac and (r,c) in atl:
                    res.append([r,c])
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 양쪽 바다에서 역방향 탐색. 시간 **O(mn)** · 추가 공간 **O(mn)**.

#### C++

```cpp
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    // 각 바다에서 같거나 더 높은 칸으로 거슬러 올라간 뒤 두 방문 집합의 교집합을 구한다.
    vector<vector<int>> pacificAtlantic(vector<vector<int>>& heights) {
        int rows = static_cast<int>(heights.size());
        int cols = static_cast<int>(heights[0].size());
        vector<vector<bool>> pacific(rows, vector<bool>(cols)), atlantic = pacific;
        for (int col = 0; col < cols; ++col) {
            visit(heights, pacific, 0, col);
            visit(heights, atlantic, rows - 1, col);
        }
        for (int row = 0; row < rows; ++row) {
            visit(heights, pacific, row, 0);
            visit(heights, atlantic, row, cols - 1);
        }
        vector<vector<int>> result;
        for (int row = 0; row < rows; ++row) {
            for (int col = 0; col < cols; ++col) {
                if (pacific[row][col] && atlantic[row][col]) {
                    result.push_back({row, col});
                }
            }
        }
        return result;
    }

private:
    void visit(const vector<vector<int>>& heights, vector<vector<bool>>& seen, int row, int col) {
        if (seen[row][col]) {
            return;
        }
        int rows = static_cast<int>(heights.size());
        int cols = static_cast<int>(heights[0].size());
        const int steps[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        vector<pair<int, int>> pending{{row, col}};
        seen[row][col] = true;
        while (!pending.empty()) {
            auto [r, c] = pending.back();
            pending.pop_back();
            for (const auto& step : steps) {
                int nr = r + step[0];
                int nc = c + step[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                    !seen[nr][nc] && heights[nr][nc] >= heights[r][c]) {
                    seen[nr][nc] = true;
                    pending.push_back({nr, nc});
                }
            }
        }
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 각 바다에서 같거나 더 높은 칸으로 거슬러 올라간 뒤 두 방문 집합의 교집합을 구한다.
    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        int rows = heights.length;
        int cols = heights[0].length;
        boolean[][] pacific = new boolean[rows][cols], atlantic = new boolean[rows][cols];
        for (int col = 0; col < cols; ++col) {
            visit(heights, pacific, 0, col);
            visit(heights, atlantic, rows - 1, col);
        }
        for (int row = 0; row < rows; ++row) {
            visit(heights, pacific, row, 0);
            visit(heights, atlantic, row, cols - 1);
        }
        List<List<Integer>> result = new ArrayList<>();
        for (int row = 0; row < rows; ++row) {
            for (int col = 0; col < cols; ++col) {
                if (pacific[row][col] && atlantic[row][col]) {
                    result.add(List.of(row, col));
                }
            }
        }
        return result;
    }

    private void visit(int[][] heights, boolean[][] seen, int row, int col) {
        if (seen[row][col]) {
            return;
        }
        int rows = heights.length;
        int cols = heights[0].length;
        int[][] steps = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        Deque<int[]> pending = new ArrayDeque<>();
        pending.push(new int[]{row, col});
        seen[row][col] = true;
        while (!pending.isEmpty()) {
            int[] cell = pending.pop();
            int r = cell[0], c = cell[1];
            for (int[] step : steps) {
                int nr = r + step[0];
                int nc = c + step[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                    !seen[nr][nc] && heights[nr][nc] >= heights[r][c]) {
                    seen[nr][nc] = true;
                    pending.push(new int[]{nr, nc});
                }
            }
        }
    }
}
```

[목차로 돌아가기](#목차)

## 75. Max Area of Island (LeetCode 695)

**난이도** 중 (Medium) · **유형** 격자 · DFS

### 문제

0은 물, 1은 육지인 격자에서 가장 큰 섬의 육지 칸 수를 반환한다. 섬이 없으면 0이다.

**제약 조건** 1 ≤ m, n ≤ 50. 섬은 상하좌우로 연결된다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L20358-L20418) · [LeetCode 문제](https://leetcode.com/problems/max-area-of-island/)

### 예시

**예시 1**

```text
입력
grid = [[0,0,1,0,0,0,0,1,0,0,0,0,0],[0,0,0,0,0,0,0,1,1,1,0,0,0],[0,1,1,0,1,0,0,0,0,0,0,0,0],[0,1,0,0,1,1,0,0,1,0,1,0,0],[0,1,0,0,1,1,0,0,1,1,1,0,0],[0,0,0,0,0,0,0,0,0,0,1,0,0],[0,0,0,0,0,0,0,1,1,1,0,0,0],[0,0,0,0,0,0,0,1,1,0,0,0,0]]

반환값
6
```

**예시 2**

```text
입력
grid = [[0,0,0,0,0,0,0,0]]

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def maxAreaOfIsland(self, grid: List[List[int]]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

미방문 육지에서 DFS를 시작하고 연결된 육지 칸 수를 합한다.

큰 섬에서 깊은 탐색 경로를 처리하도록 Python 재귀 한도를 확보했다.

#### 풀이 1. 방문 표시와 연결 요소 크기

시간 **O(mn)** · 추가 공간 **O(mn)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L20396-L20408)

```python
from typing import List
from sys import getrecursionlimit, setrecursionlimit


class Solution:
    def maxAreaOfIsland(self, grid: List[List[int]]) -> int:
        # 미방문 육지에서 DFS를 시작하고 연결된 육지 칸 수를 합한다.
        setrecursionlimit(max(getrecursionlimit(), 2628))
        ROWS,COLS = len(grid),len(grid[0])
        visit = set()
        def dfs(r,c):
            if r<0 or r>=ROWS or c<0 or c>=COLS or grid[r][c] == 0 or (r,c) in visit:
                return 0
            visit.add((r,c))
            return 1+dfs(r+1,c)+dfs(r-1,c)+dfs(r,c+1)+dfs(r,c-1)
        area = 0
        for r in range(ROWS):
            for c in range(COLS):
                area = max(area,dfs(r,c))
        return area
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 방문 표시와 연결 요소 크기. 시간 **O(mn)** · 추가 공간 **O(mn)**.

Java는 탐색 범위가 깊어져도 처리할 수 있도록 명시적인 스택을 사용한다.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 미방문 육지에서 DFS를 시작하고 연결된 육지 칸 수를 합한다.
    int maxAreaOfIsland(vector<vector<int>>& grid) {
        int rows = static_cast<int>(grid.size());
        int cols = static_cast<int>(grid[0].size());
        vector<vector<bool>> seen(rows, vector<bool>(cols));
        int best = 0;
        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                best = max(best, count(grid, seen, r, c));
            }
        }
        return best;
    }

private:
    int count(const vector<vector<int>>& grid, vector<vector<bool>>& seen, int r, int c) {
        int rows = static_cast<int>(grid.size());
        int cols = static_cast<int>(grid[0].size());
        if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == 0 || seen[r][c]) {
            return 0;
        }
        seen[r][c] = true;
        return 1 + count(grid, seen, r + 1, c) + count(grid, seen, r - 1, c)
                 + count(grid, seen, r, c + 1) + count(grid, seen, r, c - 1);
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 미방문 육지에서 DFS를 시작하고 연결된 육지 칸 수를 합한다.
    public int maxAreaOfIsland(int[][] grid) {
        int rows = grid.length;
        int cols = grid[0].length;
        boolean[][] seen = new boolean[rows][cols];
        int[][] steps = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int best = 0;
        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                if (grid[r][c] == 0 || seen[r][c]) {
                    continue;
                }
                Deque<int[]> pending = new ArrayDeque<>();
                pending.push(new int[]{r, c});
                seen[r][c] = true;
                int size = 0;
                while (!pending.isEmpty()) {
                    int[] cell = pending.pop();
                    ++size;
                    for (int[] step : steps) {
                        int nr = cell[0] + step[0], nc = cell[1] + step[1];
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                                && grid[nr][nc] == 1 && !seen[nr][nc]) {
                            seen[nr][nc] = true;
                            pending.push(new int[]{nr, nc});
                        }
                    }
                }
                best = Math.max(best, size);
            }
        }
        return best;
    }
}
```

[목차로 돌아가기](#목차)

## 76. Shortest Path in Binary Matrix (LeetCode 1091)

**난이도** 중 (Medium) · **유형** 격자 · BFS · 최단 경로

### 문제

이진 정사각 행렬에서 0인 칸만 지나 왼쪽 위에서 오른쪽 아래로 가는 최단 경로의 칸 수를 반환한다. 경로가 없으면 −1이다.

**제약 조건** 1 ≤ n ≤ 100. 상하좌우와 대각선으로 이동할 수 있다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L29326-L29396) · [LeetCode 문제](https://leetcode.com/problems/shortest-path-in-binary-matrix/)

### 예시

**예시 1**

```text
입력
grid = [[0,1],[1,0]]

반환값
2
```

**예시 2**

```text
입력
grid = [[0,0,0],[1,1,0],[1,1,0]]

반환값
4
```

**예시 3**

```text
입력
grid = [[1,0,0],[1,1,0],[1,1,0]]

반환값
-1
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def shortestPathBinaryMatrix(self, grid: List[List[int]]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

출발 칸부터 경로 길이와 함께 큐에 넣고 처음 도착한 거리에서 종료한다.

출발 상태를 좌표 한 쌍의 집합으로 만들고, 막힌 칸과 범위 밖 좌표는 큐에 추가하기 전에 걸러낸다.

#### 풀이 1. 여덟 방향 너비 우선 탐색

시간 **O(n²)** · 추가 공간 **O(n²)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L29377-L29394)

```python
from typing import List
from collections import deque


class Solution:
    def shortestPathBinaryMatrix(self, grid: List[List[int]]) -> int:
        # 출발 칸부터 경로 길이와 함께 큐에 넣고 처음 도착한 거리에서 종료한다.
        N = len(grid)
        if grid[0][0] or grid[N-1][N-1]:
            return -1
        q = deque([(0,0,1)]) # r,c,length. length 는 밖으로 꺼내도 된다
        visit = {(0, 0)}
        direct = [[0,1],[1,0],[0,-1],[-1,0],[1,1],[-1,1],[1,-1],[-1,-1]]

        while q:
            r,c,length = q.popleft()
            if r == N-1 and c == N-1:
                return length
            for dr, dc in direct:
                nr, nc = r + dr, c + dc
                if 0 <= nr < N and 0 <= nc < N and grid[nr][nc] == 0 and (nr, nc) not in visit:
                    q.append((r+dr,c+dc,length+1))
                    visit.add((r+dr,c+dc))
        return -1
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 여덟 방향 너비 우선 탐색. 시간 **O(n²)** · 추가 공간 **O(n²)**.

#### C++

```cpp
#include <array>
#include <queue>
#include <vector>

using namespace std;

class Solution {
public:
    // 출발 칸부터 경로 길이와 함께 큐에 넣고 처음 도착한 거리에서 종료한다.
    int shortestPathBinaryMatrix(vector<vector<int>>& grid) {
        int n = static_cast<int>(grid.size());
        if (grid[0][0] || grid[n - 1][n - 1]) {
            return -1;
        }
        vector<vector<bool>> seen(n, vector<bool>(n));
        queue<array<int, 3>> pending;
        pending.push({0, 0, 1});
        seen[0][0] = true;
        while (!pending.empty()) {
            auto [r, c, length] = pending.front();
            pending.pop();
            if (r == n - 1 && c == n - 1) {
                return length;
            }
            for (int dr = -1; dr <= 1; ++dr) {
                for (int dc = -1; dc <= 1; ++dc) {
                    int nr = r + dr, nc = c + dc;
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n &&
                        grid[nr][nc] == 0 && !seen[nr][nc]) {
                        seen[nr][nc] = true;
                        pending.push({nr, nc, length + 1});
                    }
                }
            }
        }
        return -1;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 출발 칸부터 경로 길이와 함께 큐에 넣고 처음 도착한 거리에서 종료한다.
    public int shortestPathBinaryMatrix(int[][] grid) {
        int n = grid.length;
        if (grid[0][0] != 0 || grid[n - 1][n - 1] != 0) {
            return -1;
        }
        boolean[][] seen = new boolean[n][n];
        Deque<int[]> pending = new ArrayDeque<>();
        pending.addLast(new int[]{0, 0, 1});
        seen[0][0] = true;
        while (!pending.isEmpty()) {
            int[] cell = pending.removeFirst();
            int r = cell[0], c = cell[1], length = cell[2];
            if (r == n - 1 && c == n - 1) {
                return length;
            }
            for (int dr = -1; dr <= 1; ++dr) {
                for (int dc = -1; dc <= 1; ++dc) {
                    int nr = r + dr, nc = c + dc;
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n &&
                        grid[nr][nc] == 0 && !seen[nr][nc]) {
                        seen[nr][nc] = true;
                        pending.addLast(new int[]{nr, nc, length + 1});
                    }
                }
            }
        }
        return -1;
    }
}
```

[목차로 돌아가기](#목차)

## 77. Redundant Connection (LeetCode 684)

**난이도** 중 (Medium) · **유형** 무향 그래프 · 유니온 파인드

### 문제

n개의 정점으로 이루어진 트리에 간선 하나가 추가됐다. 제거하면 다시 트리가 되는 간선을 찾고, 여러 개면 입력에서 가장 뒤에 나오는 간선을 반환한다.

**제약 조건** 정점은 1~n, 3 ≤ n ≤ 1,000. 중복 간선이 없고 그래프는 연결되어 있다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L10448-L10551) · [LeetCode 문제](https://leetcode.com/problems/redundant-connection/)

### 예시

**예시 1**

```text
입력
edges = [[1,2],[1,3],[2,3]]

반환값
[2,3]
```

**예시 2**

```text
입력
edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]

반환값
[1,4]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def findRedundantConnection(self, edges: List[List[int]]) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

간선을 입력 순서대로 합친다. 이미 같은 연결 요소에 속한 두 정점을 잇는 간선이 답이다.

첫 번째 코드의 부모 배열 이름과 반복형 경로 압축에서 다음 부모로 이동하는 대입을 고쳤다. 위키의 두 번째 코드도 실었다.

#### 풀이 1. 반복형 경로 압축과 크기 기준 합치기

시간 **O(n α(n))** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L10514-L10542)

```python
from typing import List


class Solution:
    def findRedundantConnection(self, edges: List[List[int]]) -> List[int]:
        # 반복형 경로 압축과 크기 기준 합치기
        parent = [i for i in range(len(edges)+1)] # +1은 그냥 0노드
        rank = [1]*(len(edges)+1)

        def find(n):
            p = n
            while p != parent[p]: # parent 를 찾을 때까지 계속 올라간다
                parent[p] = parent[parent[p]] # 별로 의미는 없는듯 이건. 걍 효율 문제
                p = parent[p]
            return p

        # return False if cant complete(already merged)
        def union(n1, n2):
            p1,p2 = find(n1),find(n2)

            if p1 == p2:
                return False

            if rank[p1] > rank[p2]: # p1 로 합친다
                parent[p2] = p1
                rank[p1] += rank[p2]
            else:
                parent[p1] = p2
                rank[p2] += rank[p1]
            return True

        for n1,n2 in edges:
            if not union(n1,n2):
                return [n1,n2]
```

#### 풀이 2. 재귀형 경로 압축과 크기 기준 합치기

시간 **O(n α(n))** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L71336-L71363)

```python
from typing import List


class Solution:
    def findRedundantConnection(self, edges: List[List[int]]) -> List[int]:
        # 재귀형 경로 압축과 크기 기준 합치기
        N = len(edges)
        par = [i for i in range(N+1)] # ith node -> parent(1 to n)
        rank = [1] * (N+1)

        def find(n):
            if n != par[n]:
                par[n] = find(par[n]) # 루트로 바꾼다
            return par[n]

        def union(n1, n2):
            p1, p2 = find(n1), find(n2)
            if p1 == p2:
                return False

            if rank[p1] > rank[p2]:
                par[p2] = p1
                rank[p1] += rank[p2]
            else:
                par[p1] = p2
                rank[p2] += rank[p1]

            return True

        for n1, n2 in edges:
            if not union(n1, n2):
                return [n1, n2]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 재귀형 경로 압축과 크기 기준 합치기. 시간 **O(n α(n))** · 추가 공간 **O(n)**.

두 풀이 모두 경로 압축과 크기 기준 합치기를 사용한다. 재귀형 경로 압축을 사용하는 풀이 2를 옮겼다.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 간선을 입력 순서대로 합친다. 이미 같은 연결 요소에 속한 두 정점을 잇는 간선이 답이다.
    vector<int> findRedundantConnection(vector<vector<int>>& edges) {
        int n = static_cast<int>(edges.size());
        vector<int> parent(n + 1), size(n + 1, 1);
        for (int i = 1; i <= n; ++i) {
            parent[i] = i;
        }
        for (const auto& edge : edges) {
            int a = find(parent, edge[0]);
            int b = find(parent, edge[1]);
            if (a == b) {
                return edge;
            }
            if (size[a] < size[b]) {
                swap(a, b);
            }
            parent[b] = a;
            size[a] += size[b];
        }
        return {};
    }

private:
    int find(vector<int>& parent, int node) {
        if (node != parent[node]) {
            parent[node] = find(parent, parent[node]);
        }
        return parent[node];
    }
};
```

#### Java

```java
class Solution {
    // 간선을 입력 순서대로 합친다. 이미 같은 연결 요소에 속한 두 정점을 잇는 간선이 답이다.
    public int[] findRedundantConnection(int[][] edges) {
        int n = edges.length;
        int[] parent = new int[n + 1], size = new int[n + 1];
        for (int i = 1; i <= n; ++i) {
            parent[i] = i;
            size[i] = 1;
        }
        for (int[] edge : edges) {
            int a = find(parent, edge[0]);
            int b = find(parent, edge[1]);
            if (a == b) {
                return edge;
            }
            if (size[a] < size[b]) {
                int saved = a;
                a = b;
                b = saved;
            }
            parent[b] = a;
            size[a] += size[b];
        }
        return new int[0];
    }

    private int find(int[] parent, int node) {
        if (node != parent[node]) {
            parent[node] = find(parent, parent[node]);
        }
        return parent[node];
    }
}
```

[목차로 돌아가기](#목차)

## 78. Word Ladder (LeetCode 127)

**난이도** 상 (Hard) · **유형** 문자열 그래프 · BFS

### 문제

beginWord에서 출발해 한 번에 한 문자만 바꿔 endWord에 도달한다. 바뀐 단어는 모두 wordList에 있어야 한다. 최단 변환열의 단어 수를 반환하고 없으면 0을 반환한다.

**제약 조건** 단어 길이 1~10, 목록 1~5,000개. 모든 단어는 같은 길이의 영문 소문자이며 목록의 단어는 유일하다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14068-L14211) · [LeetCode 문제](https://leetcode.com/problems/word-ladder/)

### 예시

**예시 1**

```text
입력
beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]

반환값
5
```

**예시 2**

```text
입력
beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log"]

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def ladderLength(self, beginWord: str, endWord: str, wordList: List[str]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

한 문자를 *로 바꾼 패턴을 공유하는 단어끼리 연결하고 BFS로 변환 횟수가 가장 적은 경로를 찾는다.

입력 단어 목록을 복사해 초기 패턴을 만들고, 이미 모두 순회한 패턴 버킷을 비워 재탐색을 줄였다.

#### 풀이 1. 와일드카드 패턴과 레벨별 BFS

시간 **O(NL²), 방문 후 패턴 버킷을 비우는 구현** · 추가 공간 **O(NL²), N은 단어 수, L은 단어 길이**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14133-L14159)

```python
from typing import List
import collections
from collections import deque


class Solution:
    def ladderLength(self, beginWord: str, endWord: str, wordList: List[str]) -> int:
        # 한 문자를 *로 바꾼 패턴을 공유하는 단어끼리 연결하고 BFS로 변환 횟수가 가장 적은 경로를 찾는다.
        if endWord not in wordList:
            return 0

        nei = collections.defaultdict(list)
        for word in [*wordList, beginWord]: # 각 단어의 패턴 만들기.각 자리를 *로 대체
            for j in range(len(word)):
                pattern = word[:j] + "*" + word[j+1:]
                nei[pattern].append(word)
        # bfs
        visit = set([beginWord])
        q = deque([beginWord])
        res = 1
        while q:
            for i in range(len(q)):
                word = q.popleft()
                if word == endWord:
                    return res
                for j in range(len(word)): # 이 단어로 패턴을 만들어낸다
                    pattern = word[:j] + "*" + word[j+1:]
                    for neiWord in nei.pop(pattern, []):
                        if neiWord not in visit:
                            visit.add(neiWord)
                            q.append(neiWord)
            res += 1
        return 0
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 와일드카드 패턴과 레벨별 BFS. 시간 **O(NL²), 방문 후 패턴 버킷을 비우는 구현** · 추가 공간 **O(NL²), N은 단어 수, L은 단어 길이**.

#### C++

```cpp
#include <algorithm>
#include <queue>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>

using namespace std;

class Solution {
public:
    // 한 문자를 *로 바꾼 패턴을 공유하는 단어끼리 연결하고 BFS로 변환 횟수가 가장 적은 경로를 찾는다.
    int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
        if (find(wordList.begin(), wordList.end(), endWord) == wordList.end()) {
            return 0;
        }
        unordered_map<string, vector<string>> buckets;
        int width = static_cast<int>(beginWord.size());
        for (const string& word : wordList) {
            for (int i = 0; i < width; ++i) {
                string pattern = word;
                pattern[i] = '*';
                buckets[pattern].push_back(word);
            }
        }
        unordered_set<string> seen{beginWord};
        queue<string> pending;
        pending.push(beginWord);
        int length = 1;
        while (!pending.empty()) {
            for (int remaining = static_cast<int>(pending.size()); remaining > 0; --remaining) {
                string word = pending.front();
                pending.pop();
                if (word == endWord) {
                    return length;
                }
                for (int i = 0; i < width; ++i) {
                    string pattern = word;
                    pattern[i] = '*';
                    auto bucket = buckets.find(pattern);
                    if (bucket == buckets.end()) {
                        continue;
                    }
                    for (const string& next : bucket->second) {
                        if (seen.insert(next).second) {
                            pending.push(next);
                        }
                    }
                    buckets.erase(bucket);
                }
            }
            ++length;
        }
        return 0;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 한 문자를 *로 바꾼 패턴을 공유하는 단어끼리 연결하고 BFS로 변환 횟수가 가장 적은 경로를 찾는다.
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        if (!wordList.contains(endWord)) {
            return 0;
        }
        Map<String, List<String>> buckets = new HashMap<>();
        int width = beginWord.length();
        for (String word : wordList) {
            for (int i = 0; i < width; ++i) {
                String pattern = word.substring(0, i) + "*" + word.substring(i + 1);
                buckets.computeIfAbsent(pattern, ignored -> new ArrayList<>()).add(word);
            }
        }
        Set<String> seen = new HashSet<>();
        seen.add(beginWord);
        Deque<String> pending = new ArrayDeque<>();
        pending.addLast(beginWord);
        int length = 1;
        while (!pending.isEmpty()) {
            for (int remaining = pending.size(); remaining > 0; --remaining) {
                String word = pending.removeFirst();
                if (word.equals(endWord)) {
                    return length;
                }
                for (int i = 0; i < width; ++i) {
                    String pattern = word.substring(0, i) + "*" + word.substring(i + 1);
                    List<String> bucket = buckets.remove(pattern);
                    if (bucket == null) {
                        continue;
                    }
                    for (String next : bucket) {
                        if (seen.add(next)) {
                            pending.addLast(next);
                        }
                    }
                }
            }
            ++length;
        }
        return 0;
    }
}
```

[목차로 돌아가기](#목차)

## 79. Min Cost to Connect All Points (LeetCode 1584)

**난이도** 중 (Medium) · **유형** 가중 무향 그래프 · 최소 신장 트리 · 프림

### 문제

좌표로 주어진 모든 점을 연결하는 최소 비용을 구한다. 점 두 개를 잇는 비용은 맨해튼 거리다.

**제약 조건** 1 ≤ points.length ≤ 1,000, 좌표는 −10⁶~10⁶이며 점이 중복되지 않는다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13132-L13211) · [LeetCode 문제](https://leetcode.com/problems/min-cost-to-connect-all-points/)

### 예시

**예시 1**

```text
입력
points = [[0,0],[2,2],[3,10],[5,2],[7,0]]

반환값
20
```

**예시 2**

```text
입력
points = [[3,12],[-2,5],[-4,1]]

반환값
18
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def minCostConnectPoints(self, points: List[List[int]]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

방문 집합에서 아직 방문하지 않은 점으로 연결되는 최저 비용 간선을 고른다.

인접 목록 딕셔너리 내포 구문에 for를 보완했다.

#### 풀이 1. 최소 힙을 이용한 프림

시간 **O(n² log n)** · 추가 공간 **O(n²)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L13178-L13201)

```python
from typing import List
import heapq


class Solution:
    def minCostConnectPoints(self, points: List[List[int]]) -> int:
        # 방문 집합에서 아직 방문하지 않은 점으로 연결되는 최저 비용 간선을 고른다.
        N = len(points)
        adj = {i: [] for i in range(N)} #i: list of [cost,node]
        for i in range(N): # 각 노드마다 모든 다른 노드와 에지 만들기
            x1,y1 = points[i]
            for j in range(i+1,N):
                x2,y2 = points[j]
                dist = abs(x1-x2)+abs(y1-y2)
                adj[i].append([dist,j])
                adj[j].append([dist,i])
        # Prim's
        res = 0
        visit = set()
        minH = [[0,0]] #[cost,point], 0에서 시작
        while len(visit)<N:
            cost,i = heapq.heappop(minH)
            if i in visit:
                continue
            res += cost
            visit.add(i)
            for neiCost,nei in adj[i]:
                if nei not in visit:
                    heapq.heappush(minH,[neiCost,nei])
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 최소 힙을 이용한 프림. 시간 **O(n² log n)** · 추가 공간 **O(n²)**.

#### C++

```cpp
#include <cstdlib>
#include <functional>
#include <queue>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    // 방문 집합에서 아직 방문하지 않은 점으로 연결되는 최저 비용 간선을 고른다.
    int minCostConnectPoints(vector<vector<int>>& points) {
        int n = static_cast<int>(points.size());
        using Edge = pair<int, int>;
        vector<vector<Edge>> graph(n);
        for (int i = 0; i < n; ++i) {
            for (int j = i + 1; j < n; ++j) {
                int cost = abs(points[i][0] - points[j][0]) + abs(points[i][1] - points[j][1]);
                graph[i].push_back({cost, j});
                graph[j].push_back({cost, i});
            }
        }
        priority_queue<Edge, vector<Edge>, greater<Edge>> pending;
        pending.push({0, 0});
        vector<bool> seen(n);
        int result = 0;
        int count = 0;
        while (count < n) {
            auto [cost, node] = pending.top();
            pending.pop();
            if (seen[node]) {
                continue;
            }
            seen[node] = true;
            ++count;
            result += cost;
            for (const auto& edge : graph[node]) {
                if (!seen[edge.second]) {
                    pending.push(edge);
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
    // 방문 집합에서 아직 방문하지 않은 점으로 연결되는 최저 비용 간선을 고른다.
    public int minCostConnectPoints(int[][] points) {
        int n = points.length;
        List<List<int[]>> graph = new ArrayList<>();
        for (int i = 0; i < n; ++i) {
            graph.add(new ArrayList<>());
        }
        for (int i = 0; i < n; ++i) {
            for (int j = i + 1; j < n; ++j) {
                int cost = Math.abs(points[i][0] - points[j][0]) + Math.abs(points[i][1] - points[j][1]);
                graph.get(i).add(new int[]{cost, j});
                graph.get(j).add(new int[]{cost, i});
            }
        }
        PriorityQueue<int[]> pending = new PriorityQueue<>(Comparator.comparingInt(edge -> edge[0]));
        pending.add(new int[]{0, 0});
        boolean[] seen = new boolean[n];
        int result = 0;
        int count = 0;
        while (count < n) {
            int[] current = pending.remove();
            int cost = current[0], node = current[1];
            if (seen[node]) {
                continue;
            }
            seen[node] = true;
            ++count;
            result += cost;
            for (int[] edge : graph.get(node)) {
                if (!seen[edge[1]]) {
                    pending.add(edge);
                }
            }
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 80. Kth Largest Element in an Array (LeetCode 215)

**난이도** 중 (Medium) · **유형** 배열 · 퀵셀렉트

### 문제

중복을 포함한 정수 배열에서 내림차순 정렬 기준 k번째 값을 반환한다.

**제약 조건** 1 ≤ k ≤ nums.length ≤ 10⁴, −10⁴ ≤ nums[i] ≤ 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16968-L17034) · [LeetCode 문제](https://leetcode.com/problems/kth-largest-element-in-an-array/)

### 예시

**예시 1**

```text
입력
nums = [3,2,1,5,6,4], k = 2

반환값
5
```

**예시 2**

```text
입력
nums = [3,2,3,1,2,4,5,5,6], k = 4

반환값
4
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

피벗으로 구간을 나누고 목표 순위가 들어 있는 쪽만 탐색한다.

정렬 풀이는 그대로 실었다. 퀵셀렉트는 무작위 피벗과 3방향 분할을 사용하도록 보완해 중복 값도 한 번에 제외하며, 탐색 범위 갱신을 반복문으로 표현했다.

#### 풀이 1. 정렬 뒤 k번째 값 읽기

시간 **O(n log n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L17008-L17010)

```python
from typing import List


class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
        # 정렬 뒤 k번째 값 읽기
        nums.sort()
        return nums[len(nums)-k]
```

#### 풀이 2. 무작위 피벗의 퀵셀렉트

시간 **기대 O(n), 최악 O(n²)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L17011-L17025)

```python
from typing import List
from random import randrange


class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
        # 무작위 피벗의 퀵셀렉트
        target = len(nums) - k
        left, right = 0, len(nums) - 1
        while left <= right:
            pivot = nums[randrange(left, right + 1)]
            low, i, high = left, left, right
            while i <= high:
                if nums[i] < pivot:
                    nums[low], nums[i] = nums[i], nums[low]
                    low += 1
                    i += 1
                elif nums[i] > pivot:
                    nums[high], nums[i] = nums[i], nums[high]
                    high -= 1
                else:
                    i += 1
            if target < low:
                right = low - 1
            elif target > high:
                left = high + 1
            else:
                return pivot
        raise ValueError("k is outside the input range")
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 무작위 피벗의 퀵셀렉트. 시간 **기대 O(n), 최악 O(n²)** · 추가 공간 **O(1)**.

무작위 피벗을 사용할 때 기대 시간으로 비교했다. 최악 입력에 대해서는 정렬의 O(n log n) 상한이 더 작다.

#### C++

```cpp
#include <algorithm>
#include <random>
#include <stdexcept>
#include <vector>

using namespace std;

class Solution {
public:
    // 피벗으로 구간을 나누고 목표 순위가 들어 있는 쪽만 탐색한다.
    int findKthLargest(vector<int>& nums, int k) {
        int target = static_cast<int>(nums.size()) - k;
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;
        mt19937 generator(random_device{}());
        while (left <= right) {
            int pivot = nums[uniform_int_distribution<int>(left, right)(generator)];
            int low = left, i = left, high = right;
            while (i <= high) {
                if (nums[i] < pivot) {
                    swap(nums[i], nums[low]);
                    ++i;
                    ++low;
                } else if (nums[i] > pivot) {
                    swap(nums[i], nums[high]);
                    --high;
                } else {
                    ++i;
                }
            }
            if (target < low) {
                right = low - 1;
            } else if (target > high) {
                left = high + 1;
            } else {
                return pivot;
            }
        }
        throw invalid_argument("k is outside the input range");
    }
};
```

#### Java

```java
import java.util.concurrent.ThreadLocalRandom;

class Solution {
    // 피벗으로 구간을 나누고 목표 순위가 들어 있는 쪽만 탐색한다.
    public int findKthLargest(int[] nums, int k) {
        int target = nums.length - k;
        int left = 0;
        int right = nums.length - 1;
        ThreadLocalRandom generator = ThreadLocalRandom.current();
        while (left <= right) {
            int pivot = nums[generator.nextInt(left, right + 1)];
            int low = left, i = left, high = right;
            while (i <= high) {
                if (nums[i] < pivot) {
                    swap(nums, i, low);
                    ++i;
                    ++low;
                } else if (nums[i] > pivot) {
                    swap(nums, i, high);
                    --high;
                } else {
                    ++i;
                }
            }
            if (target < low) {
                right = low - 1;
            } else if (target > high) {
                left = high + 1;
            } else {
                return pivot;
            }
        }
        throw new IllegalArgumentException("k is outside the input range");
    }

    private void swap(int[] nums, int a, int b) {
        int saved = nums[a];
        nums[a] = nums[b];
        nums[b] = saved;
    }
}
```

[목차로 돌아가기](#목차)

## 81. Top K Frequent Elements (LeetCode 347)

**난이도** 중 (Medium) · **유형** 해시맵 · 버킷

### 문제

정수 배열에서 자주 등장하는 원소 k개를 원하는 순서로 반환한다.

**제약 조건** 1 ≤ nums.length ≤ 10⁵. k는 서로 다른 원소 수 이하이며 원소의 집합은 유일하게 정해진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L10230-L10292) · [LeetCode 문제](https://leetcode.com/problems/top-k-frequent-elements/)

### 예시

**예시 1**

```text
입력
nums = [1,1,1,2,2,3], k = 2

반환값
[1,2]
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
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

값마다 횟수를 센 뒤 횟수를 인덱스로 한 버킷에 담고 높은 빈도부터 결과를 모은다.

#### 풀이 1. 빈도별 버킷

시간 **평균 O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L10269-L10282)

```python
from typing import List


class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        # 값마다 횟수를 센 뒤 횟수를 인덱스로 한 버킷에 담고 높은 빈도부터 결과를 모은다.
        count = {}
        freq = [[] for i in range(len(nums)+1)]
        for n in nums:
            count[n] = 1+count.get(n,0)
        for n,c in count.items():
            freq[c].append(n)
        res = []
        for i in range(len(freq)-1,0,-1):
            for n in freq[i]:
                res.append(n)
                if len(res) == k:
                    return res
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 빈도별 버킷. 시간 **평균 O(n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <unordered_map>
#include <vector>

using namespace std;

class Solution {
public:
    // 값마다 횟수를 센 뒤 횟수를 인덱스로 한 버킷에 담고 높은 빈도부터 결과를 모은다.
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> count;
        for (int value : nums) {
            ++count[value];
        }
        vector<vector<int>> buckets(nums.size() + 1);
        for (auto [value, frequency] : count) {
            buckets[frequency].push_back(value);
        }
        vector<int> result;
        for (int i = static_cast<int>(nums.size()); i > 0; --i) {
            for (int value : buckets[i]) {
                result.push_back(value);
                if (static_cast<int>(result.size()) == k) {
                    return result;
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
    // 값마다 횟수를 센 뒤 횟수를 인덱스로 한 버킷에 담고 높은 빈도부터 결과를 모은다.
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> count = new HashMap<>();
        for (int value : nums) {
            count.merge(value, 1, Integer::sum);
        }
        List<List<Integer>> buckets = new ArrayList<>();
        for (int i = 0; i <= nums.length; ++i) {
            buckets.add(new ArrayList<>());
        }
        for (Map.Entry<Integer, Integer> entry : count.entrySet()) {
            buckets.get(entry.getValue()).add(entry.getKey());
        }
        int[] result = new int[k];
        int written = 0;
        for (int i = nums.length; i > 0; --i) {
            for (int value : buckets.get(i)) {
                result[written++] = value;
                if (written == k) {
                    return result;
                }
            }
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 82. Find Median from Data Stream (LeetCode 295)

**난이도** 상 (Hard) · **유형** 자료구조 설계 · 최소 힙 · 최대 힙

### 문제

정수를 하나씩 받는 MedianFinder를 구현한다. addNum은 값을 추가하고 findMedian은 현재 중앙값을 반환한다. 값이 짝수 개면 가운데 두 값의 평균을 반환한다.

**제약 조건** −10⁵ ≤ num ≤ 10⁵, 총 호출은 최대 5 × 10⁴회다. 중앙값을 요청하기 전에 값이 하나 이상 있다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5462-L5611) · [LeetCode 문제](https://leetcode.com/problems/find-median-from-data-stream/)

### 예시

**예시 1**

```text
입력
["MedianFinder", "addNum", "addNum", "findMedian", "addNum", "findMedian"]
[[], [1], [2], [], [3], []]

반환값
[null, null, null, 1.5, null, 2.0]
```

생성자 호출과 addNum의 출력은 null이다.

### Python 보일러플레이트

```python
class MedianFinder:
    def __init__(self):
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def addNum(self, num: int) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def findMedian(self) -> float:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

두 힙의 순서를 바로잡고 크기 차이를 1 이하로 유지해 중앙값을 꼭대기에서 읽는다.

비교 분기의 콜론과 큰 힙의 길이를 확인하는 괄호를 보완했다.

#### 풀이 1. 작은 절반의 최대 힙과 큰 절반의 최소 힙

시간 **추가 O(log n), 조회 O(1)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5527-L5558)

```python
import heapq


class MedianFinder:
    def __init__(self):
        # 두 힙의 순서를 바로잡고 크기 차이를 1 이하로 유지해 중앙값을 꼭대기에서 읽는다.
        """
        initialized your data structure here.
        """
        # two heaps, large, small, minheap, maxheap
        # heaps should be equal size
        self.small, self.large = [],[]

    def addNum(self, num: int) -> None:
        # 파이선은 정렬 순서를 못바꾸나보다. 그래서 억지로 -1을 해준다.
        heapq.heappush(self.small, -1*num)

        # make sure every num in small is <= every num in large
        if (self.small and self.large and (-1*self.small[0]) > self.large[0]):
            val = -1 * heapq.heappop(self.small)
            heapq.heappush(self.large, val)

        # uneven size?
        if len(self.small) > len(self.large)+1:
            val = -1 * heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        if len(self.large) > len(self.small)+1:
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -1*val)

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return -1*self.small[0]
        if len(self.large) > len(self.small):
            return self.large[0]
        return (-1*self.small[0]+self.large[0])/2.0
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 작은 절반의 최대 힙과 큰 절반의 최소 힙. 시간 **추가 O(log n), 조회 O(1)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <functional>
#include <queue>
#include <vector>

using namespace std;

class MedianFinder {
    // 두 힙의 순서를 바로잡고 크기 차이를 1 이하로 유지해 중앙값을 꼭대기에서 읽는다.
private:
    priority_queue<int> small;
    priority_queue<int, vector<int>, greater<int>> large;

public:
    MedianFinder() = default;

    void addNum(int num) {
        small.push(num);
        if (!large.empty() && small.top() > large.top()) {
            large.push(small.top());
            small.pop();
        }
        if (small.size() > large.size() + 1) {
            large.push(small.top());
            small.pop();
        }
        if (large.size() > small.size() + 1) {
            small.push(large.top());
            large.pop();
        }
    }

    double findMedian() {
        if (small.size() > large.size()) {
            return small.top();
        }
        if (large.size() > small.size()) {
            return large.top();
        }
        return (static_cast<double>(small.top()) + large.top()) / 2;
    }
};
```

#### Java

```java
import java.util.*;

class MedianFinder {
    // 두 힙의 순서를 바로잡고 크기 차이를 1 이하로 유지해 중앙값을 꼭대기에서 읽는다.
    private final PriorityQueue<Integer> small = new PriorityQueue<>(Comparator.reverseOrder());
    private final PriorityQueue<Integer> large = new PriorityQueue<>();

    public MedianFinder() {}

    public void addNum(int num) {
        small.add(num);
        if (!large.isEmpty() && small.peek() > large.peek()) {
            large.add(small.remove());
        }
        if (small.size() > large.size() + 1) {
            large.add(small.remove());
        }
        if (large.size() > small.size() + 1) {
            small.add(large.remove());
        }
    }

    public double findMedian() {
        if (small.size() > large.size()) {
            return small.peek();
        }
        if (large.size() > small.size()) {
            return large.peek();
        }
        return ((double) small.peek() + large.peek()) / 2;
    }
}
```

[목차로 돌아가기](#목차)

## 83. K Closest Points to Origin (LeetCode 973)

**난이도** 중 (Medium) · **유형** 기하 · 최소 힙

### 문제

평면의 점들 중 원점까지 유클리드 거리가 가장 작은 k개를 반환한다. 결과 순서는 자유다.

**제약 조건** 1 ≤ k ≤ points.length ≤ 10⁴, −10⁴ < x, y < 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14819-L14895) · [LeetCode 문제](https://leetcode.com/problems/k-closest-points-to-origin/)

### 예시

**예시 1**

```text
입력
points = [[1,3],[-2,2]], k = 1

반환값
[[-2,2]]
```

**예시 2**

```text
입력
points = [[3,3],[5,-1],[-2,4]], k = 2

반환값
[[3,3],[-2,4]]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def kClosest(self, points: List[List[int]], k: int) -> List[List[int]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

제곱근 대신 거리 제곱을 비교한다. 모든 점을 힙에 담고 k개를 꺼낸다.

점들을 순회하는 for 문의 문법을 고쳤다.

#### 풀이 1. 거리 제곱으로 최소 힙 구성

시간 **O(n + k log n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14863-L14874)

```python
from typing import List
import heapq


class Solution:
    def kClosest(self, points: List[List[int]], k: int) -> List[List[int]]:
        # 제곱근 대신 거리 제곱을 비교한다. 모든 점을 힙에 담고 k개를 꺼낸다.
        minHeap = []
        for x,y in points:
            dist = (x**2)+(y**2)
            minHeap.append([dist,x,y])
        heapq.heapify(minHeap)
        res = []
        while k>0:
            dist,x,y = heapq.heappop(minHeap)
            res.append([x,y])
            k -= 1
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 거리 제곱으로 최소 힙 구성. 시간 **O(n + k log n)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <functional>
#include <queue>
#include <tuple>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    // 제곱근 대신 거리 제곱을 비교한다. 모든 점을 힙에 담고 k개를 꺼낸다.
    vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {
        using Point = tuple<int, int, int>;
        vector<Point> initial;
        for (const auto& point : points) {
            int x = point[0], y = point[1];
            initial.emplace_back(x * x + y * y, x, y);
        }
        priority_queue<Point, vector<Point>, greater<Point>> pending(greater<Point>{}, move(initial));
        vector<vector<int>> result;
        for (int i = 0; i < k; ++i) {
            auto [distance, x, y] = pending.top();
            pending.pop();
            result.push_back({x, y});
        }
        return result;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 제곱근 대신 거리 제곱을 비교한다. 모든 점을 힙에 담고 k개를 꺼낸다.
    public int[][] kClosest(int[][] points, int k) {
        record Point(int distance, int x, int y) implements Comparable<Point> {
            public int compareTo(Point other) {
                return Integer.compare(distance, other.distance);
            }
        }
        List<Point> initial = new ArrayList<>();
        for (int[] point : points) {
            int x = point[0], y = point[1];
            initial.add(new Point(x * x + y * y, x, y));
        }
        PriorityQueue<Point> pending = new PriorityQueue<>(initial);
        int[][] result = new int[k][2];
        for (int i = 0; i < k; ++i) {
            Point closest = pending.remove();
            result[i] = new int[]{closest.x(), closest.y()};
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 84. Jump Game (LeetCode 55)

**난이도** 중 (Medium) · **유형** 배열 · 그리디

### 문제

인덱스 i의 값이 앞으로 점프할 수 있는 최대 길이다. 0에서 출발해 마지막 위치에 갈 수 있는지 반환한다.

**제약 조건** 1 ≤ nums.length ≤ 10⁴, 0 ≤ nums[i] ≤ 10⁵.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7606-L7668) · [LeetCode 문제](https://leetcode.com/problems/jump-game/)

### 예시

**예시 1**

```text
입력
nums = [2,3,1,1,4]

반환값
true
```

**예시 2**

```text
입력
nums = [3,2,1,0,4]

반환값
false
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def canJump(self, nums: List[int]) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 위치에서 이미 도달 가능하다고 확인된 목표에 닿을 수 있으면 현재 위치를 새 목표로 삼는다.

#### 풀이 1. 뒤에서부터 목표를 앞당기기

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7642-L7647)

```python
from typing import List


class Solution:
    def canJump(self, nums: List[int]) -> bool:
        # 현재 위치에서 이미 도달 가능하다고 확인된 목표에 닿을 수 있으면 현재 위치를 새 목표로 삼는다.
        goal = len(nums)-1
        for i in range(len(nums)-1, -1, -1):
            if i + nums[i] >= goal:
                goal = i
        return True if goal == 0 else False
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 뒤에서부터 목표를 앞당기기. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    // 현재 위치에서 이미 도달 가능하다고 확인된 목표에 닿을 수 있으면 현재 위치를 새 목표로 삼는다.
    bool canJump(vector<int>& nums) {
        int goal = static_cast<int>(nums.size()) - 1;
        for (int i = goal; i >= 0; --i) {
            if (i + nums[i] >= goal) {
                goal = i;
            }
        }
        return goal == 0;
    }
};
```

#### Java

```java
class Solution {
    // 현재 위치에서 이미 도달 가능하다고 확인된 목표에 닿을 수 있으면 현재 위치를 새 목표로 삼는다.
    public boolean canJump(int[] nums) {
        int goal = nums.length - 1;
        for (int i = goal; i >= 0; --i) {
            if (i + nums[i] >= goal) {
                goal = i;
            }
        }
        return goal == 0;
    }
}
```

[목차로 돌아가기](#목차)

## 85. Jump Game II (LeetCode 45)

**난이도** 중 (Medium) · **유형** 배열 · 그리디

### 문제

0에서 출발하고 각 위치에 적힌 길이 이하로 앞으로 점프할 수 있을 때, 마지막 위치까지의 최소 점프 횟수를 반환한다.

**제약 조건** 1 ≤ nums.length ≤ 10⁴, 0 ≤ nums[i] ≤ 1,000. 마지막 위치에 도달 가능한 입력만 주어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7741-L7802) · [LeetCode 문제](https://leetcode.com/problems/jump-game-ii/)

### 예시

**예시 1**

```text
입력
nums = [2,3,1,1,4]

반환값
2
```

**예시 2**

```text
입력
nums = [2,3,0,1,4]

반환값
2
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def jump(self, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 점프 횟수로 닿을 수 있는 구간을 훑어 한 번 더 뛰었을 때의 맨 끝 위치를 구한다.

#### 풀이 1. 점프 횟수별 도달 구간 확장

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L7782-L7793)

```python
from typing import List


class Solution:
    def jump(self, nums: List[int]) -> int:
        # 현재 점프 횟수로 닿을 수 있는 구간을 훑어 한 번 더 뛰었을 때의 맨 끝 위치를 구한다.
        res = 0
        l=r=0 # 한번에 윈도우 크기를 나타냄

        while r < len(nums)-1: # 마지막 인덱스까지 갈 때까지. l 의 시작은 이번 바운더리의 다음 칸부터 시작한다.
            farthest = 0
            for i in range(l,r+1): # l,r 사이(포함)
                farthest = max(farthest, i+nums[i]) # 갈 수 있는 최대 거리
            l = r+1
            r = farthest
            res += 1
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 점프 횟수별 도달 구간 확장. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 현재 점프 횟수로 닿을 수 있는 구간을 훑어 한 번 더 뛰었을 때의 맨 끝 위치를 구한다.
    int jump(vector<int>& nums) {
        int left = 0, right = 0, jumps = 0;
        int last = static_cast<int>(nums.size()) - 1;
        while (right < last) {
            int farthest = right;
            for (int i = left; i <= right; ++i) {
                farthest = max(farthest, i + nums[i]);
            }
            left = right + 1;
            right = farthest;
            ++jumps;
        }
        return jumps;
    }
};
```

#### Java

```java
class Solution {
    // 현재 점프 횟수로 닿을 수 있는 구간을 훑어 한 번 더 뛰었을 때의 맨 끝 위치를 구한다.
    public int jump(int[] nums) {
        int left = 0, right = 0, jumps = 0;
        int last = nums.length - 1;
        while (right < last) {
            int farthest = right;
            for (int i = left; i <= right; ++i) {
                farthest = Math.max(farthest, i + nums[i]);
            }
            left = right + 1;
            right = farthest;
            ++jumps;
        }
        return jumps;
    }
}
```

[목차로 돌아가기](#목차)

## 86. Non-overlapping Intervals (LeetCode 435)

**난이도** 중 (Medium) · **유형** 정렬 · 구간 · 그리디

### 문제

구간 목록에서 겹침을 없애기 위해 제거해야 하는 최소 구간 수를 반환한다. 끝점에서만 만나는 구간은 겹치지 않는다.

**제약 조건** 1 ≤ intervals.length ≤ 10⁵, −5 × 10⁴ ≤ start < end ≤ 5 × 10⁴.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19402-L19512) · [LeetCode 문제](https://leetcode.com/problems/non-overlapping-intervals/)

### 예시

**예시 1**

```text
입력
intervals = [[1,2],[2,3],[3,4],[1,3]]

반환값
1
```

**예시 2**

```text
입력
intervals = [[1,2],[1,2],[1,2]]

반환값
2
```

**예시 3**

```text
입력
intervals = [[1,2],[2,3]]

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def eraseOverlapIntervals(self, intervals: List[List[int]]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

시작점 순으로 훑고 겹치는 두 구간 중 끝나는 시각이 더 늦은 구간을 제거한다.

#### 풀이 1. 겹치면 더 이른 끝점 유지

시간 **O(n log n)** · 추가 공간 **정렬 구현과 슬라이스에 따라 최대 O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L19443-L19453)

```python
from typing import List


class Solution:
    def eraseOverlapIntervals(self, intervals: List[List[int]]) -> int:
        # 시작점 순으로 훑고 겹치는 두 구간 중 끝나는 시각이 더 늦은 구간을 제거한다.
        intervals.sort()
        res=0
        prevEnd = intervals[0][1]
        for start,end in intervals[1:]:
            if start>=prevEnd: # 겹치지 않는다
                prevEnd=end
            else:
                res+=1
                prevEnd=min(end,prevEnd)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 겹치면 더 이른 끝점 유지. 시간 **O(n log n)** · 추가 공간 **정렬 구현과 슬라이스에 따라 최대 O(n)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 시작점 순으로 훑고 겹치는 두 구간 중 끝나는 시각이 더 늦은 구간을 제거한다.
    int eraseOverlapIntervals(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end());
        int removed = 0;
        int end = intervals[0][1];
        int n = static_cast<int>(intervals.size());
        for (int i = 1; i < n; ++i) {
            if (intervals[i][0] >= end) {
                end = intervals[i][1];
            } else {
                ++removed;
                end = min(end, intervals[i][1]);
            }
        }
        return removed;
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 시작점 순으로 훑고 겹치는 두 구간 중 끝나는 시각이 더 늦은 구간을 제거한다.
    public int eraseOverlapIntervals(int[][] intervals) {
        Arrays.sort(intervals, Comparator.comparingInt(interval -> interval[0]));
        int removed = 0;
        int end = intervals[0][1];
        int n = intervals.length;
        for (int i = 1; i < n; ++i) {
            if (intervals[i][0] >= end) {
                end = intervals[i][1];
            } else {
                ++removed;
                end = Math.min(end, intervals[i][1]);
            }
        }
        return removed;
    }
}
```

[목차로 돌아가기](#목차)

## 87. Gas Station (LeetCode 134)

**난이도** 중 (Medium) · **유형** 배열 · 그리디 · 순환

### 문제

원형 도로에서 i번 주유소가 주는 연료는 gas[i], 다음 지점으로 가는 비용은 cost[i]다. 빈 탱크로 한 바퀴를 돌 수 있는 시작점을 찾고, 없으면 −1을 반환한다.

**제약 조건** 1 ≤ n ≤ 10⁵, 0 ≤ gas[i], cost[i] ≤ 10⁴. 답이 있으면 유일하다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L9395-L9509) · [LeetCode 문제](https://leetcode.com/problems/gas-station/)

### 예시

**예시 1**

```text
입력
gas = [1,2,3,4,5], cost = [3,4,5,1,2]

반환값
3
```

**예시 2**

```text
입력
gas = [2,3,4], cost = [3,4,3]

반환값
-1
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def canCompleteCircuit(self, gas: List[int], cost: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

총 연료가 충분한지 먼저 확인한다. 현재 후보에서 연료가 떨어지면 실패 구간을 지나 다음 위치를 후보로 삼는다.

#### 풀이 1. 구간 잔량이 음수일 때 시작점 건너뛰기

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L9489-L9500)

```python
from typing import List


class Solution:
    def canCompleteCircuit(self, gas: List[int], cost: List[int]) -> int:
        # 총 연료가 충분한지 먼저 확인한다. 현재 후보에서 연료가 떨어지면 실패 구간을 지나 다음 위치를 후보로 삼는다.
        if sum(gas) < sum(cost):
            return -1
        # 무조건 답이 있다
        total = 0
        start = 0
        for i in range(len(gas)):
            total += (gas[i]-cost[i])
            if total < 0:
                total = 0
                start = i+1
        return start
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 구간 잔량이 음수일 때 시작점 건너뛰기. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    // 총 연료가 충분한지 먼저 확인한다. 현재 후보에서 연료가 떨어지면 실패 구간을 지나 다음 위치를 후보로 삼는다.
    int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
        int total = 0, tank = 0, start = 0;
        int n = static_cast<int>(gas.size());
        for (int i = 0; i < n; ++i) {
            int balance = gas[i] - cost[i];
            total += balance;
            tank += balance;
            if (tank < 0) {
                tank = 0;
                start = i + 1;
            }
        }
        return total < 0 ? -1 : start;
    }
};
```

#### Java

```java
class Solution {
    // 총 연료가 충분한지 먼저 확인한다. 현재 후보에서 연료가 떨어지면 실패 구간을 지나 다음 위치를 후보로 삼는다.
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int total = 0, tank = 0, start = 0;
        int n = gas.length;
        for (int i = 0; i < n; ++i) {
            int balance = gas[i] - cost[i];
            total += balance;
            tank += balance;
            if (tank < 0) {
                tank = 0;
                start = i + 1;
            }
        }
        return total < 0 ? -1 : start;
    }
}
```

[목차로 돌아가기](#목차)

## 88. Partition Labels (LeetCode 763)

**난이도** 중 (Medium) · **유형** 문자열 · 그리디

### 문제

같은 문자가 두 조각에 나뉘지 않도록 s를 가능한 한 많은 연속 조각으로 자르고, 각 조각의 길이를 반환한다.

**제약 조건** 1 ≤ s.length ≤ 500. 영문 소문자만 들어 있다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L20000-L20059) · [LeetCode 문제](https://leetcode.com/problems/partition-labels/)

### 예시

**예시 1**

```text
입력
s = "ababcbacadefegdehijhklij"

반환값
[9,7,8]
```

**예시 2**

```text
입력
s = "eccbbbbdec"

반환값
[10]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def partitionLabels(self, s: str) -> List[int]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

문자별 마지막 위치를 구하고, 조각 안의 모든 문자가 끝나는 위치에서 자른다.

위키의 서로 다른 위치에 실린 두 코드 버전을 모두 보존했다. 두 버전의 복잡도는 같다.

#### 풀이 1. 마지막 인덱스에서 조각 자르기

시간 **O(n)** · 추가 공간 **O(26)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L20038-L20050)

```python
from typing import List


class Solution:
    def partitionLabels(self, s: str) -> List[int]:
        # 마지막 인덱스에서 조각 자르기
        lastIndex = {} # char -> last index in s
        for i,c in enumerate(s):
            lastIndex[c] = i
        res = []
        size,end = 0,0
        for i,c in enumerate(s):
            size += 1
            end = max(end,lastIndex[c])
            if i == end:
                res.append(size)
                size = 0
        return res
```

#### 풀이 2. 마지막 인덱스 계산의 재등장 버전

시간 **O(n)** · 추가 공간 **O(26)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L76463-L76479)

```python
from typing import List


class Solution:
    def partitionLabels(self, s: str) -> List[int]:
        # 마지막 인덱스 계산의 재등장 버전
        lastIndex = {} # char -> last index in s

        for i,c in enumerate(s):
            lastIndex[c] = i

        res = []
        size, end = 0,0
        for i,c in enumerate(s):
            size += 1
            end = max(end, lastIndex[c])

            if i==end:
                res.append(size)
                size = 0
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 마지막 인덱스에서 조각 자르기. 시간 **O(n)** · 추가 공간 **O(26)**.

두 코드의 알고리즘과 복잡도는 같다. 위키에서 먼저 등장하는 풀이 1을 옮겼다.

#### C++

```cpp
#include <algorithm>
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // 문자별 마지막 위치를 구하고, 조각 안의 모든 문자가 끝나는 위치에서 자른다.
    vector<int> partitionLabels(string s) {
        int length = static_cast<int>(s.size());
        int last[26]{};
        for (int i = 0; i < length; ++i) {
            last[s[i] - 'a'] = i;
        }
        vector<int> result;
        int start = 0, end = 0;
        for (int i = 0; i < length; ++i) {
            end = max(end, last[s[i] - 'a']);
            if (i == end) {
                result.push_back(end - start + 1);
                start = i + 1;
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
    // 문자별 마지막 위치를 구하고, 조각 안의 모든 문자가 끝나는 위치에서 자른다.
    public List<Integer> partitionLabels(String s) {
        int length = s.length();
        int[] last = new int[26];
        for (int i = 0; i < length; ++i) {
            last[s.charAt(i) - 'a'] = i;
        }
        List<Integer> result = new ArrayList<>();
        int start = 0, end = 0;
        for (int i = 0; i < length; ++i) {
            end = Math.max(end, last[s.charAt(i) - 'a']);
            if (i == end) {
                result.add(end - start + 1);
                start = i + 1;
            }
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

## 89. House Robber II (LeetCode 213)

**난이도** 중 (Medium) · **유형** 배열 · 원형 동적 계획법

### 문제

원형으로 늘어선 집에서 서로 인접한 집을 동시에 선택하지 않을 때 얻을 수 있는 최대 금액을 구한다. 첫 집과 마지막 집도 이웃이다.

**제약 조건** 1 ≤ nums.length ≤ 100, 0 ≤ nums[i] ≤ 1,000.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6920-L6980) · [LeetCode 문제](https://leetcode.com/problems/house-robber-ii/)

### 예시

**예시 1**

```text
입력
nums = [2,3,2]

반환값
3
```

**예시 2**

```text
입력
nums = [1,2,3,1]

반환값
4
```

**예시 3**

```text
입력
nums = [1,2,3]

반환값
3
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def rob(self, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

양끝 중 한 집을 제외한 두 경우를 계산하고 큰 값을 고른다. 각 선형 문제는 직전 두 상태만 필요하다.

선형 DP helper를 클래스 메서드로 들여쓰기를 고쳤다.

#### 풀이 1. 첫 집 또는 마지막 집을 뺀 두 선형 DP

시간 **O(n)** · 추가 공간 **Python 슬라이스 O(n), C++·Java O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6957-L6965)

```python
from typing import List


class Solution:
    def rob(self, nums: List[int]) -> int:
        # 양끝 중 한 집을 제외한 두 경우를 계산하고 큰 값을 고른다. 각 선형 문제는 직전 두 상태만 필요하다.
        return max(nums[0], self.helper(nums[1:]), self.helper(nums[:-1])) # 하나만 있는 경우 처음꺼, 처음꺼 제외, 마지막꺼 제외

    def helper(self, nums):
        rob1, rob2 = 0, 0 # 포함, 미포함
        for n in nums:
            newRob = max(rob1+n,rob2)
            rob1 = rob2
            rob2 = newRob
        return rob2
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 첫 집 또는 마지막 집을 뺀 두 선형 DP. 시간 **O(n)** · 추가 공간 **Python 슬라이스 O(n), C++·Java O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 양끝 중 한 집을 제외한 두 경우를 계산하고 큰 값을 고른다. 각 선형 문제는 직전 두 상태만 필요하다.
    int rob(vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        if (n == 1) {
            return nums[0];
        }
        return max(linear(nums, 1, n), linear(nums, 0, n - 1));
    }

private:
    int linear(const vector<int>& nums, int first, int end) {
        int twoBack = 0;
        int previous = 0;
        for (int i = first; i < end; ++i) {
            int current = max(twoBack + nums[i], previous);
            twoBack = previous;
            previous = current;
        }
        return previous;
    }
};
```

#### Java

```java
class Solution {
    // 양끝 중 한 집을 제외한 두 경우를 계산하고 큰 값을 고른다. 각 선형 문제는 직전 두 상태만 필요하다.
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) {
            return nums[0];
        }
        return Math.max(linear(nums, 1, n), linear(nums, 0, n - 1));
    }

    private int linear(int[] nums, int first, int end) {
        int twoBack = 0;
        int previous = 0;
        for (int i = first; i < end; ++i) {
            int current = Math.max(twoBack + nums[i], previous);
            twoBack = previous;
            previous = current;
        }
        return previous;
    }
}
```

[목차로 돌아가기](#목차)

## 90. Maximum Product Subarray (LeetCode 152)

**난이도** 중 (Medium) · **유형** 배열 · 동적 계획법

### 문제

비어 있지 않은 연속 부분 배열 중 원소의 곱이 최대인 경우의 곱을 구한다.

**제약 조건** 1 ≤ nums.length ≤ 2 × 10⁴, −10 ≤ nums[i] ≤ 10. 접두·접미 곱과 답은 32비트 정수 범위로 주어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3675-L3735) · [LeetCode 문제](https://leetcode.com/problems/maximum-product-subarray/)

### 예시

**예시 1**

```text
입력
nums = [2,3,-2,4]

반환값
6
```

**예시 2**

```text
입력
nums = [-2,0,-1]

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

음수를 만나면 가장 작은 곱도 가장 큰 곱의 후보가 된다. 끝 위치에서의 최댓값과 최솟값을 함께 갱신한다.

매개변수 괄호를 고치고, 현재 원소를 두 번 곱하지 않도록 직전 최대·최소 곱을 먼저 보관했다.

#### 풀이 1. 끝 위치별 최대 곱과 최소 곱

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3714-L3725)

```python
from typing import List


class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        # 음수를 만나면 가장 작은 곱도 가장 큰 곱의 후보가 된다. 끝 위치에서의 최댓값과 최솟값을 함께 갱신한다.
        res = max(nums)
        curMin,curMax = 1,1
        for n in nums:
            if n == 0:
                curMin,curMax = 1,1
                continue
            tmp = curMax * n
            curMax = max(tmp, n*curMin, n)
            curMin = min(tmp, n*curMin, n)
            res = max(res, curMax)
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 끝 위치별 최대 곱과 최소 곱. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 음수를 만나면 가장 작은 곱도 가장 큰 곱의 후보가 된다. 끝 위치에서의 최댓값과 최솟값을 함께 갱신한다.
    int maxProduct(vector<int>& nums) {
        long long best = nums[0], low = 1, high = 1;
        for (int value : nums) {
            long long x = value;
            long long a = high * x, b = low * x;
            high = max({a, b, x});
            low = max(-2147483648LL, min({a, b, x}));
            best = max(best, high);
        }
        return static_cast<int>(best);
    }
};
```

#### Java

```java
class Solution {
    // 음수를 만나면 가장 작은 곱도 가장 큰 곱의 후보가 된다. 끝 위치에서의 최댓값과 최솟값을 함께 갱신한다.
    public int maxProduct(int[] nums) {
        long best = nums[0], low = 1, high = 1;
        for (int value : nums) {
            long x = value;
            long a = high * x, b = low * x;
            high = Math.max(x, Math.max(a, b));
            low = Math.max(Integer.MIN_VALUE, Math.min(x, Math.min(a, b)));
            best = Math.max(best, high);
        }
        return (int) best;
    }
}
```

[목차로 돌아가기](#목차)

## 91. Longest Palindromic Substring (LeetCode 5)

**난이도** 중 (Medium) · **유형** 문자열 · 중심 확장

### 문제

문자열 s의 연속 부분 문자열 중 가장 긴 회문 하나를 반환한다.

**제약 조건** 1 ≤ s.length ≤ 1,000. 영문자와 숫자만 있으며 최장 회문이 여럿이면 어느 것이든 가능하다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1149-L1203) · [LeetCode 문제](https://leetcode.com/problems/longest-palindromic-substring/)

### 예시

**예시 1**

```text
입력
s = "babad"

반환값
"bab"
```

**예시 2**

```text
입력
s = "cbbd"

반환값
"bb"
```

### Python 보일러플레이트

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

문자 한 개 또는 문자 사이를 중심으로 양끝 문자가 같은 동안 확장한다.

조건문의 콜론을 보완하고 탐색 중에는 길이와 시작 인덱스만 갱신해 마지막에 한 번만 자른다.

#### 풀이 1. 홀수·짝수 길이의 중심 확장

시간 **O(n²)** · 추가 공간 **O(1), 반환 문자열 제외**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L1181-L1202)

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        # 문자 한 개 또는 문자 사이를 중심으로 양끝 문자가 같은 동안 확장한다.
        start = 0
        resLen = 0

        for i in range(len(s)):
            # odd length
            l,r = i,i
            while l >= 0 and r < len(s) and s[l] == s[r]:
                if (r-l+1) > resLen:
                    start = l
                    resLen = r-l+1
                l -= 1
                r += 1
            # even length
            l,r = i,i+1
            while l >= 0 and r < len(s) and s[l] == s[r]:
                if (r-l+1) > resLen:
                    start = l
                    resLen = r-l+1
                l -= 1
                r += 1
        return s[start:start + resLen]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 홀수·짝수 길이의 중심 확장. 시간 **O(n²)** · 추가 공간 **O(1), 반환 문자열 제외**.

#### C++

```cpp
#include <string>

using namespace std;

class Solution {
public:
    // 문자 한 개 또는 문자 사이를 중심으로 양끝 문자가 같은 동안 확장한다.
    string longestPalindrome(string s) {
        int n = static_cast<int>(s.size());
        int start = 0, best = 0;
        for (int center = 0; center < n; ++center) {
            for (int parity = 0; parity < 2; ++parity) {
                int left = center, right = center + parity;
                while (left >= 0 && right < n && s[left] == s[right]) {
                    if (right - left + 1 > best) {
                        start = left;
                        best = right - left + 1;
                    }
                    --left;
                    ++right;
                }
            }
        }
        return s.substr(start, best);
    }
};
```

#### Java

```java
class Solution {
    // 문자 한 개 또는 문자 사이를 중심으로 양끝 문자가 같은 동안 확장한다.
    public String longestPalindrome(String s) {
        int n = s.length();
        int start = 0, best = 0;
        for (int center = 0; center < n; ++center) {
            for (int parity = 0; parity < 2; ++parity) {
                int left = center, right = center + parity;
                while (left >= 0 && right < n && s.charAt(left) == s.charAt(right)) {
                    if (right - left + 1 > best) {
                        start = left;
                        best = right - left + 1;
                    }
                    --left;
                    ++right;
                }
            }
        }
        return s.substring(start, start + best);
    }
}
```

[목차로 돌아가기](#목차)

## 92. Word Break (LeetCode 139)

**난이도** 중 (Medium) · **유형** 문자열 · 동적 계획법

### 문제

s를 wordDict에 있는 단어 하나 이상으로 완전히 나눌 수 있는지 반환한다. 같은 단어를 여러 번 쓸 수 있다.

**제약 조건** s 길이 1~300, 사전 크기 1~1,000, 사전 단어 길이 1~20. 영문 소문자만 주어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L10778-L10877) · [LeetCode 문제](https://leetcode.com/problems/word-break/)

### 예시

**예시 1**

```text
입력
s = "leetcode", wordDict = ["leet","code"]

반환값
true
```

**예시 2**

```text
입력
s = "applepenapple", wordDict = ["apple","pen"]

반환값
true
```

**예시 3**

```text
입력
s = "catsandog", wordDict = ["cats","dog","sand","and","cat"]

반환값
false
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def wordBreak(self, s: str, wordDict: List[str]) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 위치의 접두어가 사전 단어와 같고 그 뒤 접미사를 이미 나눌 수 있으면 현재 위치도 가능하다.

#### 풀이 1. 뒤에서부터 접미사 분할 가능성 계산

시간 **O(nDL), D는 사전 크기, L은 최대 단어 길이** · 추가 공간 **O(n + L)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L10834-L10843)

```python
from typing import List


class Solution:
    def wordBreak(self, s: str, wordDict: List[str]) -> bool:
        # 현재 위치의 접두어가 사전 단어와 같고 그 뒤 접미사를 이미 나눌 수 있으면 현재 위치도 가능하다.
        dp = [False]*(len(s)+1)
        dp[len(s)] = True
        for i in range(len(s)-1,-1,-1):
            for w in wordDict:
                if (i+len(w)) <= len(s) and s[i:i+len(w)] == w:
                    dp[i] = dp[i+len(w)]
                if dp[i]: #하나라도 찾았으면 더이상 돌 필요가 없다.
                    break
        return dp[0]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 뒤에서부터 접미사 분할 가능성 계산. 시간 **O(nDL), D는 사전 크기, L은 최대 단어 길이** · 추가 공간 **O(n + L)**.

#### C++

```cpp
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // 현재 위치의 접두어가 사전 단어와 같고 그 뒤 접미사를 이미 나눌 수 있으면 현재 위치도 가능하다.
    bool wordBreak(string s, vector<string>& wordDict) {
        int n = static_cast<int>(s.size());
        vector<bool> dp(n + 1);
        dp[n] = true;
        for (int i = n - 1; i >= 0; --i) {
            for (const string& word : wordDict) {
                int next = i + static_cast<int>(word.size());
                if (next <= n && dp[next] && s.compare(i, word.size(), word) == 0) {
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[0];
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 현재 위치의 접두어가 사전 단어와 같고 그 뒤 접미사를 이미 나눌 수 있으면 현재 위치도 가능하다.
    public boolean wordBreak(String s, List<String> wordDict) {
        int n = s.length();
        boolean[] dp = new boolean[n + 1];
        dp[n] = true;
        for (int i = n - 1; i >= 0; --i) {
            for (String word : wordDict) {
                int next = i + word.length();
                if (next <= n && dp[next] && s.startsWith(word, i)) {
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[0];
    }
}
```

[목차로 돌아가기](#목차)

## 93. Coin Change 2 (LeetCode 518)

**난이도** 중 (Medium) · **유형** 동적 계획법 · 무한 배낭

### 문제

동전 단위 coins를 필요한 만큼 사용해 amount를 만드는 조합의 수를 반환한다. 같은 동전의 순서만 다른 경우는 하나로 센다.

**제약 조건** 1 ≤ coins.length ≤ 300, 1 ≤ coins[i] ≤ 5,000, 0 ≤ amount ≤ 5,000. 동전 단위는 유일하고 답은 32비트 정수 범위다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16795-L16967) · [LeetCode 문제](https://leetcode.com/problems/coin-change-2/)

### 예시

**예시 1**

```text
입력
amount = 5, coins = [1,2,5]

반환값
4
```

**예시 2**

```text
입력
amount = 3, coins = [2]

반환값
0
```

**예시 3**

```text
입력
amount = 10, coins = [10]

반환값
1
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def change(self, amount: int, coins: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

각 동전 종류를 하나씩 추가하며 작은 금액부터 계산한다. 같은 동전을 다시 쓸 때는 현재 행의 작은 금액을 읽는다.

원문 함수에서 앞선 return 뒤에 있던 두 DP를 각각 독립 함수로 분리했다. 재귀 풀이는 긴 금액 경로에 맞춰 재귀 한도를 확보했다.

#### 풀이 1. 선택 여부를 기억하는 재귀 메모이제이션

시간 **O(cA)** · 추가 공간 **O(cA)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16859-L16879)

```python
from typing import List
from sys import getrecursionlimit, setrecursionlimit


class Solution:
    def change(self, amount: int, coins: List[int]) -> int:
        # 선택 여부를 기억하는 재귀 메모이제이션
        setrecursionlimit(max(getrecursionlimit(), 5500))
        # MEMOIZATION
        # Time: O(n*m)
        # Memory: O(n*m)
        cache = {}

        def dfs(i, a):
            if a == amount:
                return 1
            if a > amount:
                return 0
            if i == len(coins):
                return 0
            if (i, a) in cache:
                return cache[(i, a)]

            cache[(i, a)] = dfs(i, a + coins[i]) + dfs(i + 1, a)
            return cache[(i, a)]

        return dfs(0, 0)
```

#### 풀이 2. 금액과 동전을 축으로 둔 2차원 DP

시간 **O(cA)** · 추가 공간 **O(cA)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16882-L16892)

```python
from typing import List


class Solution:
    def change(self, amount: int, coins: List[int]) -> int:
        # 금액과 동전을 축으로 둔 2차원 DP
        dp = [[0] * (len(coins) + 1) for i in range(amount + 1)]
        dp[0] = [1] * (len(coins) + 1)
        for a in range(1, amount + 1):
            for i in range(len(coins) - 1, -1, -1):
                dp[a][i] = dp[a][i + 1]
                if a - coins[i] >= 0:
                    dp[a][i] += dp[a - coins[i]][i]
        return dp[amount][0]
```

#### 풀이 3. 동전 종류별로 압축한 1차원 DP

시간 **O(cA)** · 추가 공간 **O(A)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16895-L16909)

```python
from typing import List


class Solution:
    def change(self, amount: int, coins: List[int]) -> int:
        # 동전 종류별로 압축한 1차원 DP
        dp = [0] * (amount + 1)
        dp[0] = 1
        for i in range(len(coins) - 1, -1, -1):
            nextDP = [0] * (amount + 1)
            nextDP[0] = 1

            for a in range(1, amount + 1):
                nextDP[a] =  dp[a]
                if a - coins[i] >= 0:
                    nextDP[a] += nextDP[a - coins[i]]
            dp = nextDP
        return dp[amount]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 3** · 동전 종류별로 압축한 1차원 DP. 시간 **O(cA)** · 추가 공간 **O(A)**.

시간 복잡도는 같고, 한 동전 종류씩 계산하는 풀이 3이 추가 공간을 줄인다.

#### C++

```cpp
#include <algorithm>
#include <climits>
#include <vector>

using namespace std;

class Solution {
public:
    // 각 동전 종류를 하나씩 추가하며 작은 금액부터 계산한다. 같은 동전을 다시 쓸 때는 현재 행의 작은 금액을 읽는다.
    int change(int amount, vector<int>& coins) {
        vector<int> dp(amount + 1);
        dp[0] = 1;
        for (int i = static_cast<int>(coins.size()) - 1; i >= 0; --i) {
            vector<int> next(amount + 1);
            next[0] = 1;
            for (int value = 1; value <= amount; ++value) {
                long long ways = dp[value];
                if (coins[i] <= value) {
                    ways += next[value - coins[i]];
                }
                next[value] = static_cast<int>(min(ways, static_cast<long long>(INT_MAX)));
            }
            dp.swap(next);
        }
        return dp[amount];
    }
};
```

#### Java

```java
class Solution {
    // 각 동전 종류를 하나씩 추가하며 작은 금액부터 계산한다. 같은 동전을 다시 쓸 때는 현재 행의 작은 금액을 읽는다.
    public int change(int amount, int[] coins) {
        int[] dp = new int[amount + 1];
        dp[0] = 1;
        for (int i = coins.length - 1; i >= 0; --i) {
            int[] next = new int[amount + 1];
            next[0] = 1;
            for (int value = 1; value <= amount; ++value) {
                long ways = dp[value];
                if (coins[i] <= value) {
                    ways += next[value - coins[i]];
                }
                next[value] = (int) Math.min(ways, Integer.MAX_VALUE);
            }
            dp = next;
        }
        return dp[amount];
    }
}
```

[목차로 돌아가기](#목차)

## 94. Decode Ways (LeetCode 91)

**난이도** 중 (Medium) · **유형** 문자열 · 동적 계획법

### 문제

1부터 26을 A부터 Z에 대응시킬 때, 숫자 문자열 s를 해석할 수 있는 방법 수를 반환한다.

**제약 조건** 1 ≤ s.length ≤ 100. 0으로 시작하는 코드 조각은 유효하지 않다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14896-L14988) · [LeetCode 문제](https://leetcode.com/problems/decode-ways/)

### 예시

**예시 1**

```text
입력
s = "12"

반환값
2
```

**예시 2**

```text
입력
s = "226"

반환값
3
```

**예시 3**

```text
입력
s = "06"

반환값
0
```

### Python 보일러플레이트

```python
class Solution:
    def numDecodings(self, s: str) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

한 자리와 유효한 두 자리를 각각 해석한 뒤 남은 접미사의 경우의 수를 더한다.

두 자리 해석의 인덱스 경계를 고쳤다. 아래에서부터 채우는 풀이는 원문 의도에 맞춰 반복문으로 복구했다.

#### 풀이 1. 인덱스별 결과를 저장하는 재귀

시간 **O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14955-L14967)

```python
class Solution:
    def numDecodings(self, s: str) -> int:
        # 인덱스별 결과를 저장하는 재귀
        dp = {len(s):1} # 초기화는 1로. 하나짜리는 한가지니까
        def dfs(i):
            if i in dp:
                return dp[i]
            if s[i] == "0": # 0으로 시작하는건 처리 못함
                return 0
            res = dfs(i+1) # 하나짜리
            if i + 1 < len(s) and "10" <= s[i:i + 2] <= "26":
                res += dfs(i+2)
            dp[i] = res
            return res
        return dfs(0)
```

#### 풀이 2. 뒤에서 채우는 1차원 DP

시간 **O(n)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L14968-L14978)

```python
class Solution:
    def numDecodings(self, s: str) -> int:
        # 뒤에서 채우는 1차원 DP
        dp = {len(s): 1}
        for i in range(len(s) - 1, -1, -1):
            if s[i] == "0":
                dp[i] = 0
            else:
                dp[i] = dp[i + 1]
                if i + 1 < len(s) and "10" <= s[i:i + 2] <= "26":
                    dp[i] += dp[i + 2]
        return dp[0]
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 2** · 뒤에서 채우는 1차원 DP. 시간 **O(n)** · 추가 공간 **O(n)**.

풀이 2는 같은 점화식을 반복문으로 계산해 재귀 호출 스택을 줄인다.

#### C++

```cpp
#include <algorithm>
#include <climits>
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // 한 자리와 유효한 두 자리를 각각 해석한 뒤 남은 접미사의 경우의 수를 더한다.
    int numDecodings(string s) {
        int n = static_cast<int>(s.size());
        vector<int> dp(n + 1);
        dp[n] = 1;
        for (int i = n - 1; i >= 0; --i) {
            char first = s[i];
            if (first == '0') {
                continue;
            }
            long long ways = dp[i + 1];
            if (i + 1 < n && (first == '1' || (first == '2' && s[i + 1] <= '6'))) {
                ways += dp[i + 2];
            }
            dp[i] = static_cast<int>(min(ways, static_cast<long long>(INT_MAX)));
        }
        return dp[0];
    }
};
```

#### Java

```java
class Solution {
    // 한 자리와 유효한 두 자리를 각각 해석한 뒤 남은 접미사의 경우의 수를 더한다.
    public int numDecodings(String s) {
        int n = s.length();
        int[] dp = new int[n + 1];
        dp[n] = 1;
        for (int i = n - 1; i >= 0; --i) {
            char first = s.charAt(i);
            if (first == '0') {
                continue;
            }
            long ways = dp[i + 1];
            if (i + 1 < n && (first == '1' || (first == '2' && s.charAt(i + 1) <= '6'))) {
                ways += dp[i + 2];
            }
            dp[i] = (int) Math.min(ways, Integer.MAX_VALUE);
        }
        return dp[0];
    }
}
```

[목차로 돌아가기](#목차)

## 95. Maximal Square (LeetCode 221)

**난이도** 중 (Medium) · **유형** 행렬 · 메모이제이션 · 동적 계획법

### 문제

0과 1 문자로 구성된 행렬에서 모든 칸이 1인 가장 큰 정사각형의 넓이를 반환한다.

**제약 조건** 1 ≤ m, n ≤ 300. 행렬 원소는 문자 0 또는 1이다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3391-L3490) · [LeetCode 문제](https://leetcode.com/problems/maximal-square/)

### 예시

**예시 1**

```text
입력
matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]

반환값
4
```

**예시 2**

```text
입력
matrix = [["0","1"],["1","0"]]

반환값
1
```

**예시 3**

```text
입력
matrix = [["0"]]

반환값
0
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def maximalSquare(self, matrix: List[List[str]]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

각 칸을 왼쪽 위 꼭짓점으로 하는 정사각형의 최대 변 길이는 이웃 상태의 최솟값에 1을 더해 구한다.

조건문의 콜론과 정사각형 넓이의 반환을 복구했다. C++·Java는 같은 세 이웃 점화식을 반복문으로 채운다.

#### 풀이 1. 오른쪽·아래·대각선 상태 메모이제이션

시간 **O(mn)** · 추가 공간 **O(mn)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L3438-L3461)

```python
from typing import List
from sys import getrecursionlimit, setrecursionlimit


class Solution:
    def maximalSquare(self, matrix: List[List[str]]) -> int:
        # 각 칸을 왼쪽 위 꼭짓점으로 하는 정사각형의 최대 변 길이는 이웃 상태의 최솟값에 1을 더해 구한다.
        setrecursionlimit(max(getrecursionlimit(), 828))
        # dynamic programming: bottom up
        # recursive: top down
        ROWS, COLS = len(matrix), len(matrix[0])
        cache = {} # map each (r,c) -> maxLength of square

        def helper(r, c):
            if r >= ROWS or c >= COLS: # out of bound
                return 0

            if (r,c) not in cache:
                down = helper(r+1,c)
                right = helper(r,c+1)
                diag = helper(r+1,c+1)

                cache[(r,c)] = 0
                if matrix[r][c] == "1": # 그 칸이 1이면 최소 1이다
                    cache[(r,c)] = 1 + min(down,right,diag) # 셋 중 가장 작은게 확장 가능한 길이다

            return cache[(r,c)]

        helper(0,0)
        # 너비 구하기
        return max(cache.values()) ** 2
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 오른쪽·아래·대각선 상태 메모이제이션. 시간 **O(mn)** · 추가 공간 **O(mn)**.

두 언어는 같은 점화식을 반복문으로 계산했다. 원문 C++의 2차원 DP도 같은 시간과 공간 복잡도를 가진다.

#### C++

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // 각 칸을 왼쪽 위 꼭짓점으로 하는 정사각형의 최대 변 길이는 이웃 상태의 최솟값에 1을 더해 구한다.
    int maximalSquare(vector<vector<char>>& matrix) {
        int rows = static_cast<int>(matrix.size());
        int cols = static_cast<int>(matrix[0].size());
        vector<vector<int>> dp(rows + 1, vector<int>(cols + 1));
        int best = 0;
        for (int r = rows - 1; r >= 0; --r) {
            for (int c = cols - 1; c >= 0; --c) {
                if (matrix[r][c] == '1') {
                    dp[r][c] = 1 + min({dp[r + 1][c], dp[r][c + 1], dp[r + 1][c + 1]});
                    best = max(best, dp[r][c]);
                }
            }
        }
        return best * best;
    }
};
```

#### Java

```java
class Solution {
    // 각 칸을 왼쪽 위 꼭짓점으로 하는 정사각형의 최대 변 길이는 이웃 상태의 최솟값에 1을 더해 구한다.
    public int maximalSquare(char[][] matrix) {
        int rows = matrix.length;
        int cols = matrix[0].length;
        int[][] dp = new int[rows + 1][cols + 1];
        int best = 0;
        for (int r = rows - 1; r >= 0; --r) {
            for (int c = cols - 1; c >= 0; --c) {
                if (matrix[r][c] == '1') {
                    dp[r][c] = 1 + Math.min(dp[r + 1][c], Math.min(dp[r][c + 1], dp[r + 1][c + 1]));
                    best = Math.max(best, dp[r][c]);
                }
            }
        }
        return best * best;
    }
}
```

[목차로 돌아가기](#목차)

## 96. Letter Combinations of a Phone Number (LeetCode 17)

**난이도** 중 (Medium) · **유형** 문자열 · 백트래킹

### 문제

전화 키패드에 맞춰 숫자 문자열 digits가 만들 수 있는 모든 문자 조합을 반환한다.

**제약 조건** 0 ≤ digits.length ≤ 4. 숫자는 2~9다. 빈 입력의 결과는 빈 목록이다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6656-L6757) · [LeetCode 문제](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)

### 예시

**예시 1**

```text
입력
digits = "23"

반환값
["ad","ae","af","bd","be","bf","cd","ce","cf"]
```

**예시 2**

```text
입력
digits = ""

반환값
[]
```

**예시 3**

```text
입력
digits = "2"

반환값
["a","b","c"]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def letterCombinations(self, digits: str) -> List[str]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

각 자리에 해당하는 문자 중 하나를 골라 다음 자리로 이동한다.

전화 키패드 7번의 글자 배열을 pqrs로 정리했다.

#### 풀이 1. 숫자별로 가능한 문자 선택

시간 **O(dK), d는 자릿수, K는 조합 수** · 추가 공간 **O(d), Python 접두사 문자열은 O(d²)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L6674-L6698)

```python
from typing import List


class Solution:
    def letterCombinations(self, digits: str) -> List[str]:
        # 각 자리에 해당하는 문자 중 하나를 골라 다음 자리로 이동한다.
        res = []
        digitToChar = {
            "2": "abc",
            "3": "def",
            "4": "ghi",
            "5": "jkl",
            "6": "mno",
            "7": "pqrs",
            "8": "tuv",
            "9": "wxyz"
        }
        # i: 인덱스, curStr 만드는 중인 문자열
        def backtrack(i, curStr):
            # 완성한 경우
            if len(curStr) == len(digits):
                res.append(curStr)
                return

            for c in digitToChar[digits[i]]:
                # 이번 글자를 포함한 것
                backtrack(i+1,curStr+c)
        if digits:
            backtrack(0,"")
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 숫자별로 가능한 문자 선택. 시간 **O(dK), d는 자릿수, K는 조합 수** · 추가 공간 **O(d), Python 접두사 문자열은 O(d²)**.

#### C++

```cpp
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // 각 자리에 해당하는 문자 중 하나를 골라 다음 자리로 이동한다.
    vector<string> letterCombinations(string digits) {
        vector<string> result;
        if (!digits.empty()) {
            string current;
            visit(digits, 0, current, result);
        }
        return result;
    }

private:
    void visit(const string& digits, int i, string& current, vector<string>& result) {
        static const string keys[] = {"abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
        if (i == static_cast<int>(digits.size())) {
            result.push_back(current);
            return;
        }
        const string& letters = keys[digits[i] - '2'];
        for (int j = 0; j < static_cast<int>(letters.size()); ++j) {
            current.push_back(letters[j]);
            visit(digits, i + 1, current, result);
            current.pop_back();
        }
    }
};
```

#### Java

```java
import java.util.*;

class Solution {
    // 각 자리에 해당하는 문자 중 하나를 골라 다음 자리로 이동한다.
    public List<String> letterCombinations(String digits) {
        List<String> result = new ArrayList<>();
        if (!digits.isEmpty()) {
            StringBuilder current = new StringBuilder();
            visit(digits, 0, current, result);
        }
        return result;
    }

    private void visit(String digits, int i, StringBuilder current, List<String> result) {
        String[] keys = {"abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
        if (i == digits.length()) {
            result.add(current.toString());
            return;
        }
        String letters = keys[digits.charAt(i) - '2'];
        for (int j = 0; j < letters.length(); ++j) {
            current.append(letters.charAt(j));
            visit(digits, i + 1, current, result);
            current.setLength(current.length() - 1);
        }
    }
}
```

[목차로 돌아가기](#목차)

## 97. Word Search (LeetCode 79)

**난이도** 중 (Medium) · **유형** 격자 · 백트래킹

### 문제

문자 격자의 상하좌우 인접 칸을 이어 word를 만들 수 있는지 반환한다. 한 경로에서 같은 칸은 두 번 사용하지 않는다.

**제약 조건** 1 ≤ m, n ≤ 6, 1 ≤ word.length ≤ 15. 영문 대소문자가 사용된다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L8069-L8175) · [LeetCode 문제](https://leetcode.com/problems/word-search/)

### 예시

**예시 1**

```text
입력
board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED"

반환값
true
```

**예시 2**

```text
입력
board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "SEE"

반환값
true
```

**예시 3**

```text
입력
board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCB"

반환값
false
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def exist(self, board: List[List[str]], word: str) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

현재 문자가 맞는 칸만 방문한다. 해당 경로가 끝나면 표시를 되돌려 다른 경로에서 다시 쓸 수 있게 한다.

조건식의 잘못된 줄 연결 문자를 제거했다.

#### 풀이 1. 경로 방문을 되돌리는 DFS

시간 **O(mn·3ᴸ), L은 단어 길이** · 추가 공간 **O(L)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L8116-L8138)

```python
from typing import List


class Solution:
    def exist(self, board: List[List[str]], word: str) -> bool:
        # 현재 문자가 맞는 칸만 방문한다. 해당 경로가 끝나면 표시를 되돌려 다른 경로에서 다시 쓸 수 있게 한다.
        ROWS, COLS = len(board), len(board[0])
        path = set() # 같은 칸을 두번 못가게

        def dfs(r,c,i):
            if i == len(word): # 끝까지 찾았다
                return True
            if (r<0 or c<0 or r>=ROWS or c>=COLS  # out of bound
                or word[i] != board[r][c]  # 글자가 다르다
                or (r,c) in path): # 이미 갔던 칸이다
                return False

            path.add((r,c)) # 방문
            res = (dfs(r+1,c,i+1) or dfs(r-1,c,i+1) or dfs(r,c+1,i+1) or dfs(r,c-1,i+1))

            path.remove((r,c)) # 백트랙
            return res

        for r in range(ROWS):
            for c in range(COLS):
                if dfs(r,c,0):
                    return True
        return False
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 경로 방문을 되돌리는 DFS. 시간 **O(mn·3ᴸ), L은 단어 길이** · 추가 공간 **O(L)**.

#### C++

```cpp
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // 현재 문자가 맞는 칸만 방문한다. 해당 경로가 끝나면 표시를 되돌려 다른 경로에서 다시 쓸 수 있게 한다.
    bool exist(vector<vector<char>>& board, string word) {
        int rows = static_cast<int>(board.size());
        int cols = static_cast<int>(board[0].size());
        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                if (match(board, word, r, c, 0)) {
                    return true;
                }
            }
        }
        return false;
    }

private:
    bool match(vector<vector<char>>& board, const string& word, int r, int c, int i) {
        if (i == static_cast<int>(word.size())) {
            return true;
        }
        int rows = static_cast<int>(board.size());
        int cols = static_cast<int>(board[0].size());
        if (r < 0 || r >= rows || c < 0 || c >= cols || board[r][c] != word[i]) {
            return false;
        }
        char original = board[r][c];
        board[r][c] = 0;
        bool found = match(board, word, r + 1, c, i + 1) || match(board, word, r - 1, c, i + 1)
            || match(board, word, r, c + 1, i + 1) || match(board, word, r, c - 1, i + 1);
        board[r][c] = original;
        return found;
    }
};
```

#### Java

```java
class Solution {
    // 현재 문자가 맞는 칸만 방문한다. 해당 경로가 끝나면 표시를 되돌려 다른 경로에서 다시 쓸 수 있게 한다.
    public boolean exist(char[][] board, String word) {
        int rows = board.length;
        int cols = board[0].length;
        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                if (match(board, word, r, c, 0)) {
                    return true;
                }
            }
        }
        return false;
    }

    private boolean match(char[][] board, String word, int r, int c, int i) {
        if (i == word.length()) {
            return true;
        }
        int rows = board.length;
        int cols = board[0].length;
        if (r < 0 || r >= rows || c < 0 || c >= cols || board[r][c] != word.charAt(i)) {
            return false;
        }
        char original = board[r][c];
        board[r][c] = 0;
        boolean found = match(board, word, r + 1, c, i + 1) || match(board, word, r - 1, c, i + 1)
            || match(board, word, r, c + 1, i + 1) || match(board, word, r, c - 1, i + 1);
        board[r][c] = original;
        return found;
    }
}
```

[목차로 돌아가기](#목차)

## 98. Palindrome Partitioning (LeetCode 131)

**난이도** 중 (Medium) · **유형** 문자열 · 백트래킹 · 회문

### 문제

문자열 s를 모든 조각이 회문이 되도록 나누는 방법을 모두 반환한다.

**제약 조건** 1 ≤ s.length ≤ 16. 영문 소문자만 주어진다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5393-L5461) · [LeetCode 문제](https://leetcode.com/problems/palindrome-partitioning/)

### 예시

**예시 1**

```text
입력
s = "aab"

반환값
[["a","a","b"],["aa","b"]]
```

**예시 2**

```text
입력
s = "a"

반환값
[["a"]]
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def partition(self, s: str) -> List[List[str]]:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

각 시작점에서 회문인 조각을 선택해 다음 위치로 진행하고 전체를 덮으면 결과를 저장한다.

보조 회문 검사 함수를 클래스 메서드로 옮기고 백트래킹 호출의 들여쓰기를 맞췄다.

#### 풀이 1. 회문인 접두사만 선택하는 DFS

시간 **O(n·2ⁿ)** · 추가 공간 **O(n)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L5430-L5451)

```python
from typing import List


class Solution:
    def partition(self, s: str) -> List[List[str]]:
        # 각 시작점에서 회문인 조각을 선택해 다음 위치로 진행하고 전체를 덮으면 결과를 저장한다.
        res = []
        part = []

        def dfs(i):
            if i >= len(s): # 끝까지 왔으니 지금 결과를 추가
                res.append(part.copy())
                return
            for j in range(i,len(s)):
                if self.isPali(s,i,j): # i 부터 j 까지의 서브스트링이 회문인가
                    part.append(s[i:j+1])
                    dfs(j+1) # 다음 위치부터 반복
                    part.pop() # backtrack
        dfs(0)
        return res

    def isPali(self,s,l,r):
        while l<r:
            if s[l] != s[r]:
                return False
            l,r = l+1,r-1
        return True
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 회문인 접두사만 선택하는 DFS. 시간 **O(n·2ⁿ)** · 추가 공간 **O(n)**.

#### C++

```cpp
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // 각 시작점에서 회문인 조각을 선택해 다음 위치로 진행하고 전체를 덮으면 결과를 저장한다.
    vector<vector<string>> partition(string s) {
        vector<vector<string>> result;
        vector<string> current;
        visit(s, 0, current, result);
        return result;
    }

private:
    void visit(const string& s, int start, vector<string>& current, vector<vector<string>>& result) {
        int n = static_cast<int>(s.size());
        if (start == n) {
            result.push_back(current);
            return;
        }
        for (int end = start; end < n; ++end) {
            if (isPalindrome(s, start, end)) {
                current.push_back(s.substr(start, end - start + 1));
                visit(s, end + 1, current, result);
                current.pop_back();
            }
        }
    }

    bool isPalindrome(const string& s, int left, int right) {
        while (left < right) {
            if (s[left++] != s[right--]) {
                return false;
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
    // 각 시작점에서 회문인 조각을 선택해 다음 위치로 진행하고 전체를 덮으면 결과를 저장한다.
    public List<List<String>> partition(String s) {
        List<List<String>> result = new ArrayList<>();
        List<String> current = new ArrayList<>();
        visit(s, 0, current, result);
        return result;
    }

    private void visit(String s, int start, List<String> current, List<List<String>> result) {
        int n = s.length();
        if (start == n) {
            result.add(new ArrayList<>(current));
            return;
        }
        for (int end = start; end < n; ++end) {
            if (isPalindrome(s, start, end)) {
                current.add(s.substring(start, end + 1));
                visit(s, end + 1, current, result);
                current.remove(current.size() - 1);
            }
        }
    }

    private boolean isPalindrome(String s, int left, int right) {
        while (left < right) {
            if (s.charAt(left++) != s.charAt(right--)) {
                return false;
            }
        }
        return true;
    }
}
```

[목차로 돌아가기](#목차)

## 99. Design Add and Search Words Data Structure (LeetCode 211)

**난이도** 중 (Medium) · **유형** 트라이 · 자료구조 설계 · DFS

### 문제

WordDictionary는 addWord로 단어를 저장하고 search로 패턴과 일치하는 단어가 있는지 반환한다. 검색의 점 하나는 임의의 문자 하나와 일치한다.

**제약 조건** 단어에는 소문자를 사용한다. 위키 원문 기준 길이 1~500, 연산 최대 5 × 10⁴회다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11883-L12041) · [LeetCode 문제](https://leetcode.com/problems/design-add-and-search-words-data-structure/)

### 예시

**예시 1**

```text
입력
["WordDictionary","addWord","addWord","addWord","search","search","search","search"]
[[],["bad"],["dad"],["mad"],["pad"],["bad"],[".ad"],["b.."]]

반환값
[null,null,null,null,false,true,true,true]
```

생성자 호출과 addWord의 출력은 null이다.

### Python 보일러플레이트

```python
class WordDictionary:
    def __init__(self):
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def addWord(self, word: str) -> None:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError

    def search(self, word: str) -> bool:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

일반 문자는 해당 자식으로 내려가고 점은 모든 자식으로 분기한다. 문자열 끝에서는 단어 종료 표시를 확인한다.

와일드카드 반복문의 콜론을 추가하고, 문자가 트라이에 없을 때 실패하도록 분기 조건을 바로잡았다.

#### 풀이 1. 트라이에서 와일드카드 분기

시간 **추가 O(L), 검색 O(T), T는 방문한 트라이 노드 수** · 추가 공간 **저장 O(S), 검색 호출 스택 O(L)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11931-L11962)

```python
class TrieNode:
    def __init__(self):
        self.children = {} # 해시맵
        self.word = False
class WordDictionary:
    def __init__(self):
        # 일반 문자는 해당 자식으로 내려가고 점은 모든 자식으로 분기한다. 문자열 끝에서는 단어 종료 표시를 확인한다.
        self.root = TrieNode()
    def addWord(self, word: str) -> None:
        cur = self.root
        for c in word:
            if c not in cur.children:
                cur.children[c] = TrieNode()
            cur = cur.children[c]
        cur.word = True
    def search(self, word: str) -> bool:
        def dfs(j, root):
            # 재귀로 만든다
            cur = root
            for i in range(j, len(word)):
                c = word[i]
                if c == ".":
                    #백트래킹 재귀
                    for child in cur.children.values():
                        if dfs(i+1,child): # 다음 글자부터 다시 매칭
                            return True
                    return False
                else:
                    if c not in cur.children:
                        return False
                    cur = cur.children[c]
            return cur.word
        return dfs(0,self.root)
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 트라이에서 와일드카드 분기. 시간 **추가 O(L), 검색 O(T), T는 방문한 트라이 노드 수** · 추가 공간 **저장 O(S), 검색 호출 스택 O(L)**.

#### C++

```cpp
#include <algorithm>
#include <memory>
#include <string>
#include <unordered_map>

using namespace std;

class WordDictionary {
    // 일반 문자는 해당 자식으로 내려가고 점은 모든 자식으로 분기한다. 문자열 끝에서는 단어 종료 표시를 확인한다.
private:
    struct Node {
        unordered_map<char, unique_ptr<Node>> children;
        bool terminal = false;
    };
    Node root;

    bool match(const Node& start, const string& word, int begin) {
        const Node* current = &start;
        int length = static_cast<int>(word.size());
        for (int i = begin; i < length; ++i) {
            char c = word[i];
            if (c == '.') {
                for (const auto& entry : current->children) {
                    if (match(*entry.second, word, i + 1)) {
                        return true;
                    }
                }
                return false;
            }
            auto found = current->children.find(c);
            if (found == current->children.end()) {
                return false;
            }
            current = found->second.get();
        }
        return current->terminal;
    }

public:
    WordDictionary() = default;

    void addWord(string word) {
        Node* current = &root;
        for (char c : word) {
            auto& child = current->children[c];
            if (!child) {
                child = make_unique<Node>();
            }
            current = child.get();
        }
        current->terminal = true;
    }

    bool search(string word) {
        return match(root, word, 0);
    }
};
```

#### Java

```java
import java.util.*;

class WordDictionary {
    // 일반 문자는 해당 자식으로 내려가고 점은 모든 자식으로 분기한다. 문자열 끝에서는 단어 종료 표시를 확인한다.
    private static class Node {
        final Map<Character, Node> children = new HashMap<>();
        boolean terminal;
    }
    private final Node root = new Node();

    private boolean match(Node start, String word, int begin) {
        Node current = start;
        int length = word.length();
        for (int i = begin; i < length; ++i) {
            char c = word.charAt(i);
            if (c == '.') {
                for (Node child : current.children.values()) {
                    if (match(child, word, i + 1)) {
                        return true;
                    }
                }
                return false;
            }
            current = current.children.get(c);
            if (current == null) {
                return false;
            }
        }
        return current.terminal;
    }

    public WordDictionary() {}

    public void addWord(String word) {
        Node current = root;
        for (int i = 0; i < word.length(); ++i) {
            char c = word.charAt(i);
            current = current.children.computeIfAbsent(c, ignored -> new Node());
        }
        current.terminal = true;
    }

    public boolean search(String word) {
        return match(root, word, 0);
    }
}
```

[목차로 돌아가기](#목차)

## 100. Single Number (LeetCode 136)

**난이도** 하 (Easy) · **유형** 배열 · 비트 연산

### 문제

정수 배열에서 다른 원소는 모두 두 번 나오고 하나만 한 번 등장할 때, 한 번 등장한 수를 반환한다.

**제약 조건** 1 ≤ nums.length ≤ 3 × 10⁴, −3 × 10⁴ ≤ nums[i] ≤ 3 × 10⁴. 선형 시간과 상수 추가 공간이 요구된다.

[위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L22315-L22369) · [LeetCode 문제](https://leetcode.com/problems/single-number/)

### 예시

**예시 1**

```text
입력
nums = [2,2,1]

반환값
1
```

**예시 2**

```text
입력
nums = [4,1,2,1,2]

반환값
4
```

**예시 3**

```text
입력
nums = [1]

반환값
1
```

### Python 보일러플레이트

```python
from typing import List


class Solution:
    def singleNumber(self, nums: List[int]) -> int:
        # 여기에 구현을 작성하세요.
        raise NotImplementedError
```

### Python 풀이

같은 값을 XOR하면 0이 되므로 모든 값을 XOR한 결과에는 단독으로 나온 값만 남는다.

#### 풀이 1. XOR로 같은 값 상쇄

시간 **O(n)** · 추가 공간 **O(1)**. [원문 코드](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L22353-L22357)

```python
from typing import List


class Solution:
    def singleNumber(self, nums: List[int]) -> int:
        # 같은 값을 XOR하면 0이 되므로 모든 값을 XOR한 결과에는 단독으로 나온 값만 남는다.
        res = 0 # n^0=n
        for n in nums:
            res = n^res
        return res
```

### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · XOR로 같은 값 상쇄. 시간 **O(n)** · 추가 공간 **O(1)**.

#### C++

```cpp
#include <vector>

using namespace std;

class Solution {
public:
    // 같은 값을 XOR하면 0이 되므로 모든 값을 XOR한 결과에는 단독으로 나온 값만 남는다.
    int singleNumber(vector<int>& nums) {
        int result = 0;
        for (int value : nums) {
            result ^= value;
        }
        return result;
    }
};
```

#### Java

```java
class Solution {
    // 같은 값을 XOR하면 0이 되므로 모든 값을 XOR한 결과에는 단독으로 나온 값만 남는다.
    public int singleNumber(int[] nums) {
        int result = 0;
        for (int value : nums) {
            result ^= value;
        }
        return result;
    }
}
```

[목차로 돌아가기](#목차)

---

## 보너스 6문제

1~100번은 정렬·탐색·그래프·동적 계획법의 대표 풀이를 익히는 순서다. 보너스는 같은 위키 원문에 Python 풀이가 있으면서 최근 회사별 태그나 공개 면접 회고에서 다시 확인된 문제로 골랐다. 두 회사별 자료는 LeetCode 태그의 스냅샷이다. 아래 수치는 Amazon, Google, Meta, Microsoft, Bloomberg의 30일 표에서 해당 문제가 나온 회사 수다. 7월·10월은 자료 기준일이며, 면접 건수나 전체 채용 시장의 출제율은 이 수치로 추정할 수 없다. [7월 12일 태그 자료](https://github.com/snehasishroy/leetcode-companywise-interview-questions/blob/e095c259cfd036e3ddb6886e84d7075c2faac477/README.md) · [10월 20일 태그 갱신](https://github.com/liquidslr/leetcode-company-wise-problems/commit/2b71796266751b4736a7ef180efb6847879166ee)

| 번호 | 문제 | 난이도 | 유형 | 선정 근거 |
| --- | --- | --- | --- | --- |
| B01 | [Median of Two Sorted Arrays · 4](#b01-median-of-two-sorted-arrays-leetcode-4) | 상 (Hard) | 이진 탐색 · 파티션 | 7월 4/5개사, 10월 4/5개사 |
| B02 | [Remove Duplicates from Sorted Array · 26](#b02-remove-duplicates-from-sorted-array-leetcode-26) | 하 (Easy) | 정렬 배열 · 제자리 두 포인터 | 7월 4/5개사, 10월 4/5개사 |
| B03 | [Longest Common Prefix · 14](#b03-longest-common-prefix-leetcode-14) | 하 (Easy) | 문자열 · 수직 비교 | 7월 4/5개사, 10월 3/5개사 |
| B04 | [Merge Sorted Array · 88](#b04-merge-sorted-array-leetcode-88) | 하 (Easy) | 정렬 배열 · 제자리 병합 | 7월 3/5개사, 10월 3/5개사 |
| B05 | [Palindrome Number · 9](#b05-palindrome-number-leetcode-9) | 하 (Easy) | 정수 · 자릿수 비교 | 7월 4/5개사, 10월 4/5개사 |
| B06 | [First Unique Character in a String · 387](#b06-first-unique-character-in-a-string-leetcode-387) | 하 (Easy) | 문자열 · 빈도표 | 2026년 9월 공개 Delta Air Lines 면접 기록 |

### B01. Median of Two Sorted Arrays (LeetCode 4)

**난이도** 상 (Hard) · **유형** 이진 탐색 · 파티션

#### 문제

비내림차순으로 정렬된 두 배열을 합쳤을 때의 중앙값을 반환한다. 전체 원소가 짝수 개라면 가운데 두 값의 평균을 반환한다.

**제약 조건** 각 배열의 길이는 0~1,000, 두 배열의 길이의 합은 1~2,000이다. 원소는 −10⁶~10⁶이며 시간 복잡도는 `O(log(m + n))`을 만족해야 한다. [위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4874-L4973) · [LeetCode 문제](https://leetcode.com/problems/median-of-two-sorted-arrays/)

#### 예시

| 입력 | 반환값 |
| --- | --- |
| `nums1 = [1, 3], nums2 = [2]` | `2.0` |
| `nums1 = [1, 2], nums2 = [3, 4]` | `2.5` |

#### Python 보일러플레이트

```python
from typing import List


class Solution:
    def findMedianSortedArrays(self, nums1: List[int], nums2: List[int]) -> float:
        raise NotImplementedError
```

#### Python 풀이

##### 풀이 1. 짧은 배열의 분할점을 이진 탐색

짧은 배열에서 왼쪽에 들어갈 원소 수를 고르면 다른 배열의 분할점은 자동으로 정해진다. 각 배열의 왼쪽 끝값이 반대 배열의 오른쪽 첫 값 이하일 때 분할이 유효하다. 홀수 개일 때는 오른쪽에서 가장 작은 값, 짝수 개일 때는 왼쪽 최댓값과 오른쪽 최솟값의 평균이 답이다.

원문의 누락된 콜론을 보완하고 분할 위치를 각 배열에서 왼쪽에 들어갈 원소 수로 표현했다. 시간 **O(log(min(m, n) + 1))** · 추가 공간 **O(1)**. [원문 Python 풀이](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L4930-L4961)

```python
from typing import List


class Solution:
    def findMedianSortedArrays(self, nums1: List[int], nums2: List[int]) -> float:
        a, b = nums1, nums2
        if len(a) > len(b):
            a, b = b, a

        total = len(a) + len(b)
        half = total // 2
        left, right = 0, len(a)
        while left <= right:
            cut_a = left + (right - left) // 2
            cut_b = half - cut_a

            # 분할점이 배열 끝에 있으면 없는 경계를 무한대로 처리한다.
            a_left = a[cut_a - 1] if cut_a else float("-inf")
            a_right = a[cut_a] if cut_a < len(a) else float("inf")
            b_left = b[cut_b - 1] if cut_b else float("-inf")
            b_right = b[cut_b] if cut_b < len(b) else float("inf")

            if a_left <= b_right and b_left <= a_right:
                right_min = min(a_right, b_right)
                if total % 2:
                    return float(right_min)
                return (max(a_left, b_left) + right_min) / 2
            if a_left > b_right:
                right = cut_a - 1
            else:
                left = cut_a + 1

        raise ValueError("Inputs must be sorted")
```

#### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 짧은 배열의 분할점을 이진 탐색.

##### C++

```cpp
#include <algorithm>
#include <limits>
#include <stdexcept>
#include <vector>

class Solution {
public:
    double findMedianSortedArrays(std::vector<int>& nums1, std::vector<int>& nums2) {
        const auto& a = nums1.size() <= nums2.size() ? nums1 : nums2;
        const auto& b = nums1.size() <= nums2.size() ? nums2 : nums1;
        const int m = static_cast<int>(a.size());
        const int n = static_cast<int>(b.size());
        const int half = (m + n) / 2;
        const long long low = std::numeric_limits<long long>::lowest();
        const long long high = std::numeric_limits<long long>::max();
        int left = 0;
        int right = m;

        while (left <= right) {
            const int cutA = left + (right - left) / 2;
            const int cutB = half - cutA;
            const long long aLeft = cutA > 0 ? a[cutA - 1] : low;
            const long long aRight = cutA < m ? a[cutA] : high;
            const long long bLeft = cutB > 0 ? b[cutB - 1] : low;
            const long long bRight = cutB < n ? b[cutB] : high;

            if (aLeft <= bRight && bLeft <= aRight) {
                const long long rightMin = std::min(aRight, bRight);
                if ((m + n) % 2 != 0) {
                    return static_cast<double>(rightMin);
                }
                return (std::max(aLeft, bLeft) + rightMin) / 2.0;
            }
            if (aLeft > bRight) {
                right = cutA - 1;
            } else {
                left = cutA + 1;
            }
        }
        throw std::invalid_argument("Inputs must be sorted");
    }
};
```

##### Java

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        int[] a = nums1.length <= nums2.length ? nums1 : nums2;
        int[] b = nums1.length <= nums2.length ? nums2 : nums1;
        int total = a.length + b.length;
        int half = total / 2;
        int left = 0;
        int right = a.length;

        while (left <= right) {
            int cutA = left + (right - left) / 2;
            int cutB = half - cutA;
            long aLeft = cutA > 0 ? a[cutA - 1] : Long.MIN_VALUE;
            long aRight = cutA < a.length ? a[cutA] : Long.MAX_VALUE;
            long bLeft = cutB > 0 ? b[cutB - 1] : Long.MIN_VALUE;
            long bRight = cutB < b.length ? b[cutB] : Long.MAX_VALUE;

            if (aLeft <= bRight && bLeft <= aRight) {
                long rightMin = Math.min(aRight, bRight);
                if (total % 2 != 0) {
                    return rightMin;
                }
                return (Math.max(aLeft, bLeft) + rightMin) / 2.0;
            }
            if (aLeft > bRight) {
                right = cutA - 1;
            } else {
                left = cutA + 1;
            }
        }
        throw new IllegalArgumentException("Inputs must be sorted");
    }
}
```

[보너스 목차로 돌아가기](#보너스-6문제)

### B02. Remove Duplicates from Sorted Array (LeetCode 26)

**난이도** 하 (Easy) · **유형** 정렬 배열 · 제자리 두 포인터

#### 문제

비내림차순 배열 `nums`를 제자리에서 갱신해 서로 다른 값이 앞에서부터 한 번씩만 나오게 한다. 고유한 값의 개수 `k`를 반환하며, 채점은 `nums`의 처음 `k`칸만 확인한다.

**제약 조건** 1 ≤ nums.length ≤ 3 × 10⁴, −100 ≤ nums[i] ≤ 100. 상대 순서를 유지하고 추가 공간은 상수여야 한다. [위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L17738-L17811) · [LeetCode 문제](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

#### 예시

| 입력 | 반환값 | 갱신 후 확인할 구간 |
| --- | --- | --- |
| `nums = [1, 1, 2]` | `2` | `[1, 2]` |
| `nums = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]` | `5` | `[0, 1, 2, 3, 4]` |

#### Python 보일러플레이트

```python
from typing import List


class Solution:
    def removeDuplicates(self, nums: List[int]) -> int:
        raise NotImplementedError
```

#### Python 풀이

##### 풀이 1. 읽기 위치와 다음 쓰기 위치 유지

정렬 배열에서는 같은 값이 연속으로 나타난다. 읽기 포인터가 직전 값과 다른 값을 만날 때만 쓰기 포인터 위치에 기록한다. 시간 **O(n)** · 추가 공간 **O(1)**. [원문 Python 풀이](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L17795-L17802)

```python
from typing import List


class Solution:
    def removeDuplicates(self, nums: List[int]) -> int:
        write = 1  # 첫 값은 항상 유지한다.
        for read in range(1, len(nums)):
            if nums[read] != nums[read - 1]:
                nums[write] = nums[read]
                write += 1
        return write
```

#### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 읽기 위치와 다음 쓰기 위치 유지.

##### C++

```cpp
#include <vector>

class Solution {
public:
    int removeDuplicates(std::vector<int>& nums) {
        int write = 1;
        for (int read = 1; read < static_cast<int>(nums.size()); ++read) {
            if (nums[read] != nums[read - 1]) {
                nums[write++] = nums[read];
            }
        }
        return write;
    }
};
```

##### Java

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        int write = 1;
        for (int read = 1; read < nums.length; ++read) {
            if (nums[read] != nums[read - 1]) {
                nums[write++] = nums[read];
            }
        }
        return write;
    }
}
```

[보너스 목차로 돌아가기](#보너스-6문제)

### B03. Longest Common Prefix (LeetCode 14)

**난이도** 하 (Easy) · **유형** 문자열 · 수직 비교

#### 문제

문자열 배열의 모든 문자열이 공유하는 가장 긴 접두사를 반환한다. 공통 접두사가 없으면 빈 문자열을 반환한다.

**제약 조건** 문자열은 1~200개다. 각 문자열의 길이는 0~200이고, 원소가 있으면 영문 소문자로 이루어진다. [위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L17213-L17284) · [LeetCode 문제](https://leetcode.com/problems/longest-common-prefix/)

#### 예시

| 입력 | 반환값 |
| --- | --- |
| `strs = ["flower", "flow", "flight"]` | `"fl"` |
| `strs = ["dog", "racecar", "car"]` | `""` |

#### Python 보일러플레이트

```python
from typing import List


class Solution:
    def longestCommonPrefix(self, strs: List[str]) -> str:
        raise NotImplementedError
```

#### Python 풀이

##### 풀이 1. 첫 문자열을 기준으로 한 자리씩 비교

모든 문자열의 같은 인덱스에 같은 문자가 있는 동안 위치를 늘린다. 더 짧은 문자열을 만났거나 문자가 다르면 현재 위치 앞까지가 답이다.

원문의 조건을 `and`에서 `or`로 고쳐 빈 문자열과 길이가 다른 문자열에서 인덱스 범위를 먼저 확인한다. 접두사는 반환할 때 한 번만 잘라낸다. 시간 **O(k(ℓ + 1))**, `k`는 문자열 수, `ℓ`은 최단 문자열 길이 · 추가 공간 **O(1)**. [원문 Python 풀이](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L17245-L17252)

```python
from typing import List


class Solution:
    def longestCommonPrefix(self, strs: List[str]) -> str:
        first = strs[0]
        for i, char in enumerate(first):
            for word in strs:
                # 짧은 문자열은 문자에 접근하기 전에 걸러낸다.
                if i == len(word) or word[i] != char:
                    return first[:i]
        return first
```

#### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 첫 문자열을 기준으로 한 자리씩 비교.

##### C++

```cpp
#include <string>
#include <vector>

class Solution {
public:
    std::string longestCommonPrefix(std::vector<std::string>& strs) {
        const auto& first = strs.front();
        for (std::size_t i = 0; i < first.size(); ++i) {
            for (const auto& word : strs) {
                if (i == word.size() || word[i] != first[i]) {
                    return first.substr(0, i);
                }
            }
        }
        return first;
    }
};
```

##### Java

```java
class Solution {
    public String longestCommonPrefix(String[] strs) {
        String first = strs[0];
        for (int i = 0; i < first.length(); ++i) {
            char expected = first.charAt(i);
            for (String word : strs) {
                if (i == word.length() || word.charAt(i) != expected) {
                    return first.substring(0, i);
                }
            }
        }
        return first;
    }
}
```

[보너스 목차로 돌아가기](#보너스-6문제)

### B04. Merge Sorted Array (LeetCode 88)

**난이도** 하 (Easy) · **유형** 정렬 배열 · 제자리 병합

#### 문제

비내림차순 배열 `nums1`의 처음 `m`개 값과 비내림차순 배열 `nums2`의 `n`개 값을 합친다. 정렬된 결과를 길이 `m + n`인 `nums1`에 직접 저장한다.

**제약 조건** 0 ≤ m, n ≤ 200, 1 ≤ m + n ≤ 200. 원소는 −10⁹~10⁹다. `nums1`의 뒤쪽 `n`칸은 결과를 저장할 공간이다. [위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11808-L11882) · [LeetCode 문제](https://leetcode.com/problems/merge-sorted-array/)

#### 예시

| 입력 | 갱신된 `nums1` |
| --- | --- |
| `nums1 = [1, 2, 3, 0, 0, 0], m = 3, nums2 = [2, 5, 6], n = 3` | `[1, 2, 2, 3, 5, 6]` |
| `nums1 = [1], m = 1, nums2 = [], n = 0` | `[1]` |
| `nums1 = [0], m = 0, nums2 = [1], n = 1` | `[1]` |

#### Python 보일러플레이트

```python
from typing import List


class Solution:
    def merge(self, nums1: List[int], m: int, nums2: List[int], n: int) -> None:
        raise NotImplementedError
```

#### Python 풀이

##### 풀이 1. 큰 값부터 배열 끝에 기록

남은 값 중 큰 값을 골라 `nums1`의 뒤쪽부터 채우면 읽지 않은 `nums1` 값을 덮어쓰지 않는다. `nums2`에서 남은 값은 앞쪽에 복사한다. 원문의 반환 타입 문법과 쓰기 대상 변수명을 고쳤다. 시간 **O(m + n)** · 추가 공간 **O(1)**. [원문 Python 풀이](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L11856-L11871)

```python
from typing import List


class Solution:
    def merge(self, nums1: List[int], m: int, nums2: List[int], n: int) -> None:
        write = m + n - 1
        while m > 0 and n > 0:
            if nums1[m - 1] > nums2[n - 1]:
                nums1[write] = nums1[m - 1]
                m -= 1
            else:
                nums1[write] = nums2[n - 1]
                n -= 1
            write -= 1

        # nums1 쪽에 남은 값은 이미 알맞은 위치에 있다.
        while n > 0:
            nums1[write] = nums2[n - 1]
            n -= 1
            write -= 1
```

#### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 큰 값부터 배열 끝에 기록.

##### C++

```cpp
#include <vector>

class Solution {
public:
    void merge(std::vector<int>& nums1, int m, std::vector<int>& nums2, int n) {
        int write = m + n - 1;
        while (n > 0) {
            if (m > 0 && nums1[m - 1] > nums2[n - 1]) {
                nums1[write--] = nums1[--m];
            } else {
                nums1[write--] = nums2[--n];
            }
        }
    }
};
```

##### Java

```java
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int write = m + n - 1;
        while (n > 0) {
            if (m > 0 && nums1[m - 1] > nums2[n - 1]) {
                nums1[write--] = nums1[--m];
            } else {
                nums1[write--] = nums2[--n];
            }
        }
    }
}
```

[보너스 목차로 돌아가기](#보너스-6문제)

### B05. Palindrome Number (LeetCode 9)

**난이도** 하 (Easy) · **유형** 정수 · 자릿수 비교

#### 문제

정수 `x`를 왼쪽과 오른쪽에서 각각 읽었을 때 표현이 같은지 판별한다. 음수의 맨 앞에는 부호가 있으므로 회문으로 처리하지 않는다.

**제약 조건** −2³¹ ≤ x ≤ 2³¹ − 1. 위키의 추가 도전은 문자열로 변환하지 않고 푸는 것이다. [위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16466-L16532) · [LeetCode 문제](https://leetcode.com/problems/palindrome-number/)

#### 예시

| 입력 | 반환값 |
| --- | --- |
| `x = 121` | `true` |
| `x = -121` | `false` |
| `x = 10` | `false` |

#### Python 보일러플레이트

```python
class Solution:
    def isPalindrome(self, x: int) -> bool:
        raise NotImplementedError
```

#### Python 풀이

##### 풀이 1. 양끝 자릿수를 정수 연산으로 비교

가장 높은 자릿수의 나눗셈 기준을 구한다. 양끝 숫자가 맞으면 두 자리를 없애고 나눗셈 기준을 100으로 나눈다. 위키는 문자열 변환도 언급하지만 Python 코드는 정수 연산 풀이를 싣고 있다. 원문의 나눗셈을 정수 나눗셈으로 보완했다. 시간 **O(d)**, `d`는 자릿수 · 추가 공간 **O(1)**. [원문 Python 풀이](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L16510-L16523)

```python
class Solution:
    def isPalindrome(self, x: int) -> bool:
        if x < 0:
            return False

        divisor = 1
        while divisor <= x // 10:
            divisor *= 10

        while x:
            if x // divisor != x % 10:
                return False
            # 양끝 두 자리만 제거한다.
            x = (x % divisor) // 10
            divisor //= 100

        return True
```

#### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 양끝 자릿수를 정수 연산으로 비교.

##### C++

```cpp
class Solution {
public:
    bool isPalindrome(int x) {
        if (x < 0) {
            return false;
        }

        int divisor = 1;
        while (divisor <= x / 10) {
            divisor *= 10;
        }

        while (x != 0) {
            if (x / divisor != x % 10) {
                return false;
            }
            x = (x % divisor) / 10;
            divisor /= 100;
        }
        return true;
    }
};
```

##### Java

```java
class Solution {
    public boolean isPalindrome(int x) {
        if (x < 0) {
            return false;
        }

        int divisor = 1;
        while (divisor <= x / 10) {
            divisor *= 10;
        }

        while (x != 0) {
            if (x / divisor != x % 10) {
                return false;
            }
            x = (x % divisor) / 10;
            divisor /= 100;
        }
        return true;
    }
}
```

[보너스 목차로 돌아가기](#보너스-6문제)

### B06. First Unique Character in a String (LeetCode 387)

**난이도** 하 (Easy) · **유형** 문자열 · 빈도표

#### 문제

문자열 `s`에서 전체에 한 번만 등장하는 문자 중 가장 앞에 있는 문자의 인덱스를 반환한다. 그런 문자가 없으면 −1을 반환한다.

**제약 조건** 1 ≤ s.length ≤ 10⁵. 영문 소문자만 주어진다. [위키 원문](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L45581-L45639) · [LeetCode 문제](https://leetcode.com/problems/first-unique-character-in-a-string/) · [Delta Air Lines 면접 기록](https://github.com/kajal-52/leetcode-by-company/blob/a9c8ed879a0bd385f9e8696c22468218b4b6599e/DeltaAirLines.txt#L9-L16)

#### 예시

| 입력 | 반환값 |
| --- | --- |
| `s = "leetcode"` | `0` |
| `s = "loveleetcode"` | `2` |
| `s = "aabb"` | `-1` |

#### Python 보일러플레이트

```python
class Solution:
    def firstUniqChar(self, s: str) -> int:
        raise NotImplementedError
```

#### Python 풀이

##### 풀이 1. 전체 빈도를 센 뒤 왼쪽부터 확인

첫 순회에서 문자별 등장 횟수를 세고, 두 번째 순회에서 빈도가 1인 첫 문자의 위치를 반환한다. 시간 **O(n)** · 추가 공간 **O(1)**, 소문자 26개. [원문 Python 풀이](https://github.com/Pegasus02K/study-wiki/blob/661d6efb4ad199c4901453514606680a2a4ed789/study/algorithmstudy/misc_algo3.txt#L45627-L45637)

```python
from collections import defaultdict


class Solution:
    def firstUniqChar(self, s: str) -> int:
        count = defaultdict(int)
        for char in s:
            count[char] += 1

        # 문자열 순서로 돌아야 가장 앞에 있는 유일 문자를 고를 수 있다.
        for i, char in enumerate(s):
            if count[char] == 1:
                return i
        return -1
```

#### 가장 효율적인 풀이의 C++ · Java 구현

**선택한 Python 풀이 1** · 전체 빈도를 센 뒤 왼쪽부터 확인. 두 번 순회하는 흐름을 유지하고 문자 빈도는 소문자 26칸의 배열에 저장한다.

##### C++

```cpp
#include <array>
#include <string>

class Solution {
public:
    int firstUniqChar(std::string s) {
        std::array<int, 26> count{};
        for (char c : s) {
            ++count[c - 'a'];
        }
        for (int i = 0; i < static_cast<int>(s.size()); ++i) {
            if (count[s[i] - 'a'] == 1) {
                return i;
            }
        }
        return -1;
    }
};
```

##### Java

```java
class Solution {
    public int firstUniqChar(String s) {
        int[] count = new int[26];
        for (int i = 0; i < s.length(); ++i) {
            ++count[s.charAt(i) - 'a'];
        }
        for (int i = 0; i < s.length(); ++i) {
            if (count[s.charAt(i) - 'a'] == 1) {
                return i;
            }
        }
        return -1;
    }
}
```

[보너스 목차로 돌아가기](#보너스-6문제) · [전체 목차로 돌아가기](#목차)
