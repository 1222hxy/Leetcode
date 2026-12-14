# LeetCode practice

I keep my first attempts in the root directory and revisit problems in [review/](review/). The notes below are in Chinese.

## Three places to start

- [Binary search](704.py) · Why does `right = mid` work when the search interval is `[left, right)`?
- [Longest substring without repeating characters](review/3.py) · Two ways to shrink a sliding window when a character repeats.
- [Spiral Matrix II](59.py) · Compare the index arithmetic in the first version with the explicit layer boundaries in the second.

Problem 2 is a list-based arithmetic exercise. The linked-list version is still open.

## 刷题记录

记录在 [力扣（LeetCode 中国）](https://leetcode.cn/) 上的 Python 刷题练习、思路笔记和复习代码。

## 题目目录

按题号升序排列，点击题目标题可查看力扣原题，点击文件可查看本地练习代码。

| 题号 | 题目标题 | 练习代码 | 复习代码 |
| --- | --- | --- | --- |
| 1 | [两数之和](https://leetcode.cn/problems/two-sum/) | [1.py](1.py) | [review/1.py](review/1.py) |
| 2 | [两数相加](https://leetcode.cn/problems/add-two-numbers/) | [2.py](2.py) | 待补充 |
| 3 | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/) | [3.py](3.py) | [review/3.py](review/3.py) |
| 26 | [删除有序数组中的重复项](https://leetcode.cn/problems/remove-duplicates-from-sorted-array/) | [26.py](26.py) | [review/26.py](review/26.py) |
| 59 | [螺旋矩阵 II](https://leetcode.cn/problems/spiral-matrix-ii/) | [59.py](59.py) | — |
| 167 | [两数之和 II - 输入有序数组](https://leetcode.cn/problems/two-sum-ii-input-array-is-sorted/) | [167.py](167.py) | [review/167.py](review/167.py) |
| 209 | [长度最小的子数组](https://leetcode.cn/problems/minimum-size-subarray-sum/) | [209.py](209.py) | [review/209.py](review/209.py) |
| 704 | [二分查找](https://leetcode.cn/problems/binary-search/) | [704.py](704.py) | [review/704.py](review/704.py) |

## 目录说明

- 根目录的 `<题号>.py`：对应题目的练习代码及思路笔记。
- `review/`：复习时重新编写的代码，同一道题可以保留多种写法。
- `.vscode/`：项目的 Python 环境及 Ruff 格式化配置。

第 2 题目前使用 Python 列表进行数位相加练习；力扣原题要求使用链表接口。

## 维护方式

新增题目时，以力扣题号命名文件，并在上表对应位置补充题号、中文标题、原题链接和代码链接。添加复习代码后，更新对应的复习代码列。
