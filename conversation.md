# 明确 HanziSimilarBs.similarList() 返回值不可变性

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-56

---

**User**

HanziSimilarBs.similarList()  中  CollectionUtil.isEmpty(mapList)  检查后返回  Collections.emptyList() ，但  emptyList()  是不可变列表，调用方如果尝试修改返回的列表会抛出  UnsupportedOperationException 。请在 Javadoc 中明确说明返回值不可变，或返回  new ArrayList<>() 。

**Assistant**

我来帮你修复这个问题。首先让我找到相关的代码文件。

我找到了问题。在 `similarList` 方法中，当列表为空时返回 `Collections.emptyList()`（不可变），但非空时返回 `new ArrayList<>()`（可变），这是不一致的。让我修复这个问题。

同时，让我检查一下是否有测试文件以及项目中是否有类似的模式：


很好，只有一处使用了 `Collections.emptyList()`。现在我来修复它，将其改为返回 `new ArrayList<>()` 以保持与非空分支的一致性（非空分支也是返回可变的 `ArrayList`）。



现在让我检查一下 `Collections` 是否还在文件中被使用，如果没有使用了可以移除导入：



`Collections` 已经不再使用了，让我移除这个无用的导入：





现在让我运行测试来验证修复是否正确。首先查看一下项目的构建配置：







这是一个 Maven 项目。让我检查一下测试文件和 pom.xml：








让我查看一下 `similarList` 相关的测试，确保修复不会破坏现有功能：










让我运行 Maven 编译和测试来验证修复是否正确：

















编译成功！现在运行测试：





















所有测试都通过了！让我再确认一下最终的修改内容：





















修复完成！以下是修改总结：

## 修改内容

**文件**: [HanziSimilarBs.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-56/src/main/java/com/github/houbb/nlp/hanzi/similar/bs/HanziSimilarBs.java#L272-L274)

### 问题
`similarList()` 方法在 `mapList` 为空时返回 `Collections.emptyList()`，这是一个**不可变列表**。如果调用方尝试修改返回的列表（如 `add()`、`remove()` 等），会抛出 `UnsupportedOperationException`。

而非空分支返回的是 `new ArrayList<>()`，这是**可变列表**。两者行为不一致。

### 修复方案
将第 273 行的 `return Collections.emptyList();` 改为 `return new ArrayList<>();`

这样做的好处：
1. **行为一致性**：空列表和非空列表都返回可变的 `ArrayList`
2. **防御性编程**：与注释中"返回新的列表，防御编程"的设计理念一致
3. **避免异常**：调用方无需担心返回值是否可修改

### 附带修改
移除了不再使用的 `import java.util.Collections;` 导入语句。

### 验证结果
- ✅ 编译通过
- ✅ 所有 8 个测试通过（1 个跳过）

---

