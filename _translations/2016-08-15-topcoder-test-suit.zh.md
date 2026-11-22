---
ref: 2016-08-15-topcoder-test-suit
lang: zh
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "为 TopCoder 打造一套本地测试套件"
subtitle: "Arena 用起来实在太糟心了，我还是更喜欢自己在本地刷题"
---

好久没写博客了，这次我决定试着用英文来写。

这学期我有一门必修课叫 `Specilised Programming`，主要讲算法。参考教材是*《算法设计与分析基础（第 3 版）》*（*Introduction to The Design and Analysis of Algorithm (3e.)*）。

这门课每周都要求我们提交一份练习报告，而题目都来自 `TopCoder`。

不过我发现一件很麻烦的事：所有测试用例都得手动一个一个复制粘贴，简直不能忍！于是我用 JUnit 写了这个程序，用来模拟在线评测系统（OJ）。

## 使用方法

- 克隆仓库：https://github.com/MewX/MyPracticeInOne/tree/master/TopCoder
- 使用 IntelliJ IDEA 打开项目
- 在 [`TopCoder Archive`](https://www.topcoder.com/tc?module=ProblemArchive) 中找一道题
- 为这道题创建一个解题类，并从题目详情页下载测试用例网页文件，保存到 "testdata/" 目录
- 为该类和目标方法创建一个 JUnit 测试
- 直接调用我写的工具库就行啦！

## 项目结构

### org/mewx/topcoder/problems

这个目录存放所有的解题代码。

### org/mewx/topcoder/test

这个目录存放所有的测试代码。

所有测试代码都应为 JUnit 测试类，并且可以直接调用通用的测试工具方法。  

### testdata/

这个目录存放包含完整测试用例集的网页文件。

测试用例示例：

    public class TheLotteryBothDivsTest {
        private final double DELTA = 1e-9;

        @Test
        public void find() throws Exception {
            List<ParsedResultMeta> parsedResultMeta = TestUtils.parseTestData(TestUtils.getFileContentById(TheLotteryBothDivs.id));
            for (int i = 0; i < parsedResultMeta.size(); i ++) {
                assertEquals(TestUtils.getFailureMessage(i, parsedResultMeta.size(), BuiltinParser.parseToString(parsedResultMeta.get(i).getTestArgs())),
                        BuiltinParser.parseToDouble(parsedResultMeta.get(i).getExpectedResult()),
                        new TheLotteryBothDivs().find(BuiltinParser.parseToStringArray(parsedResultMeta.get(i).getTestArgs())), DELTA);
            }
            System.out.println(TestUtils.getSuccessMessage(parsedResultMeta.size()));
        }
    }
