---
name: code-review
description: 进行全面、建设性的代码审查，确保质量和安全性。适用于审查Pull Request、检查代码质量、识别漏洞或进行安全审计。涵盖最佳实践、SOLID原则、安全漏洞、性能分析和测试覆盖。
allowed-tools: 读取 搜索 全局匹配
metadata:
  tags: 代码审查, 代码质量, 安全性, 最佳实践, PR审查
  platforms: Trae
---


# 代码审查

## 何时使用此技能
- 审查Pull Request
- 检查代码质量
- 对实现提供反馈
- 识别潜在漏洞
- 提出改进建议
- 安全审计
- 性能分析

## 指导步骤

### 步骤0: 理解上下文

**阅读PR描述**:
- 此次变更的目标是什么?
- 解决了哪些问题?
- 有什么特殊注意事项?

**检查范围**:
- 修改了多少文件?
- 修改类型? (新功能、bug修复、重构)
- 是否包含测试?

### 步骤1：任务拆分（由大模型完成）

**目标**：自动识别并拆分所有文件对（如 `xxx.h` 和 `xxx.cpp`）。

**输入要求**：
- 用户提供的代码库根目录路径（如 `src/`）
- 可选过滤条件（如特定模块/目录）

**执行流程**：
1. **文件扫描**：
   - 递归扫描代码库中的所有 `.h` 和 `.cpp` 文件
   - 记录完整文件路径（如 `src/core/UserManager.h`）

2. **智能配对规则**：
   - 基于文件名基础部分匹配（去除扩展名后的文件名）
   - 例如：`UserManager.h` 和 `UserManager.cpp` 匹配成功
   - 支持多层级目录匹配（如 `ui/widgets/Dialog.h` 与 `ui/widgets/Dialog.cpp`）

3. **异常处理**：
   - 标记未配对文件（如仅存在头文件的 `Util.h`）
   - 生成未配对文件清单作为附加报告

**输出结构**：
```json
{
  "task_list": [
    {
      "header_file": "src/core/UserManager.h",
      "source_file": "src/core/UserManager.cpp",
      "module": "core"
    },
    {
      "header_file": "src/ui/MainWindow.h",
      "source_file": "src/ui/MainWindow.cpp",
      "module": "ui"
    }
  ],
  "unpaired_files": [
    {"file": "src/utils/Logger.h", "type": "header-only"},
    {"file": "src/legacy/OldDataParser.cpp", "type": "source-only"}
  ]
}
```

### 步骤2: 高层次审查

**架构和设计**:
- 方案是否合理?
- 是否与现有模式一致?
- 是否存在更简单的替代方案?
- 代码位置是否恰当?

**代码组织**:
- 职责分离是否清晰?
- 抽象层级是否适当?
- 文件/文件夹结构是否合理?

### 步骤3: 详细代码审查

**命名规范**:
- [ ] 变量: 描述性强、有意义的名称
- [ ] 函数: 以动词为基础，目的明确
- [ ] 类: 以名词为基础，单一职责
- [ ] 常量: 真正的常量用UPPER_CASE
- [ ] 除非广为人知，否则避免缩写

**函数**:
- [ ] 单一职责
- [ ] 合理长度 (理想情况下<50行)
- [ ] 清晰的输入和输出
- [ ] 最小化副作用
- [ ] 适当的错误处理

**类和对象**:
- [ ] 单一职责原则
- [ ] 开闭原则
- [ ] 里氏替换原则
- [ ] 接口隔离原则
- [ ] 依赖倒置原则

**错误处理**:
- [ ] 所有错误都被捕获和处理
- [ ] 有意义的错误信息
- [ ] 适当的日志记录
- [ ] 没有静默失败
- [ ] UI友好的错误提示

**代码质量**:
- [ ] 没有代码重复 (DRY)
- [ ] 没有死代码
- [ ] 没有注释掉的代码
- [ ] 没有魔法数字
- [ ] 格式一致

### 步骤4: 安全审查

**输入验证**:
- [ ] 所有用户输入已验证
- [ ] 类型检查
- [ ] 范围检查
- [ ] 格式验证

**认证与授权**:
- [ ] 适当的认证检查
- [ ] 敏感操作的授权
- [ ] 会话管理
- [ ] 密码处理 (哈希、加盐)

**数据保护**:
- [ ] 没有硬编码密钥
- [ ] 敏感数据加密
- [ ] 防止SQL注入
- [ ] 防止XSS
- [ ] CSRF防护

**依赖项**:
- [ ] 没有易受攻击的包
- [ ] 依赖项保持最新
- [ ] 最小化依赖使用

### 步骤5: 性能审查

**算法**:
- [ ] 合适的算法选择
- [ ] 合理的时间复杂度
- [ ] 合理的空间复杂度
- [ ] 没有不必要的循环

**数据库**:
- [ ] 高效查询
- [ ] 适当的索引
- [ ] 防止N+1查询
- [ ] 连接池

**缓存**:
- [ ] 适当的缓存策略
- [ ] 缓存失效处理
- [ ] 合理的内存使用

**资源管理**:
- [ ] 文件正确关闭
- [ ] 连接释放
- [ ] 防止内存泄漏

### 步骤6: 测试审查

**测试覆盖**:
- [ ] 新代码有单元测试
- [ ] 需要时有集成测试
- [ ] 覆盖边缘情况
- [ ] 测试错误情况

**测试质量**:
- [ ] 测试可读
- [ ] 测试可维护
- [ ] 测试确定性
- [ ] 没有测试相互依赖
- [ ] 适当的测试数据设置/清理

**测试命名**:
```cpp
// 好
void TestUserCreation_WithValidData_Succeeds()
{
    // 测试逻辑
}

// 坏
void Test1()
{
    // ...
}
```

### 步骤7: 文档审查

**代码注释**:
- [ ] 复杂逻辑已解释
- [ ] 没有显而易见的注释
- [ ] TODOs有工单
- [ ] 注释准确

**函数文档**:
```cpp
/**
 * 计算含税总价
 *
 * @param items 需要计算总价的项目列表
 * @param tax_rate 税率，小数形式 (例如，0.1表示10%)
 *
 * @return 含税总价
 *
 * @throws std::invalid_argument 如果tax_rate为负数
 */
Decimal calculateTotal(const QList& items, double tax_rate)
{
    if (tax_rate < 0.0) {
        throw std::invalid_argument("Tax rate cannot be negative");
    }
    // 实现逻辑
}
```

**README/文档**:
- [ ] 需要时更新README
- [ ] API文档已更新
- [ ] 重大变更有迁移指南

### 步骤8: 提供反馈

**建设性反馈**:
```
✅ 好:
"考虑将此逻辑提取到单独函数中，以提高可测试性和可重用性:

bool validateEmail(const QString& email)
{
    const QStringList parts = email.split('@');
    return parts.size() == 2 && 
           !parts[0].isEmpty() && 
           parts[1].contains('.');
}

这样更容易测试并在代码库中重用。"

❌ 坏:
"这是错误的。重写它。"
```

**具体反馈**:
```
✅ 好:
"第45行，这个查询可能导致N+1问题。考虑使用
QSqlQuery::prepare() 和绑定参数来在单个查询中获取相关对象。"

❌ 坏:
"这里存在性能问题。"
```

**优先处理问题**:
- 🔴 严重: 安全性、数据丢失、主要bug
- 🟡 重要: 性能、可维护性
- 🟢 优化项: 风格、小改进

**认可好的工作**:
```
"这里很好地使用了策略模式！这使得将来添加
新的支付方式变得容易。"
```

### 步骤9：生成审查报告

**执行要求**：
- 基于步骤2-8的审查结果生成标准化报告
- 统一输出到根目录 `code_review_reports/` 目录

**报告生成规范**：
1. **目录结构**：
   ```
   root/
   └── code_review_reports/
       ├── core/
       │   └── UserManager.h-cpp_report.md
       ├── ui/
       │   └── MainWindow.h-cpp_report.md
       └── unpaired_report.md
   ```

2. **报告模板**：
   ```markdown
   # [核心模块] UserManager.h/cpp 审查报告

   ## 审查摘要
   - 审查状态: ✅ 通过 / ⚠️ 待改进 / ❌ 阻断问题
   - 严重问题数: 🔴 3
   - 性能优化项: 🟡 2
   - 风格建议: 🟢 5

   ## 详细审查
   ### 1. 架构设计
   - [SOLID原则] 符合单一职责原则
   - [代码位置] 文件位于 `core/` 模块合理

   ### 2. 安全审查
   - [🔴] 第45行：未验证用户输入长度，可能导致缓冲区溢出
   - [建议] 使用 `QByteArray::mid()` 限制输入长度

   ### 3. 性能优化
   - [🟡] 第89行：频繁内存分配，建议使用对象池
   - [示例] 
     ```cpp
     // 建议改为
     static QThreadStorage<QNetworkAccessManager*> managers;
     ```
    ```

3. **报告归档**：
   - 自动创建版本化存档（如 `code_review_reports_v1.2.tar.gz`）
   - 生成校验码文件（`SHA256SUMS`）
   - 保留历史报告（如 `archive/2024-03-15/`）

**输出验证**：
```bash
# 报告目录验证脚本示例
find code_review_reports -type f -name "*.md" | xargs grep -l "审查状态"
# 预期输出：显示所有报告文件路径
```

## 审查清单

### 功能性
- [ ] 代码实现预期功能
- [ ] 处理了边缘情况
- [ ] 处理了错误情况
- [ ] 没有明显bug

### 代码质量
- [ ] 清晰、描述性强的命名
- [ ] 函数小而专注
- [ ] 没有代码重复
- [ ] 与代码库风格一致
- [ ] 没有代码异味

### 安全性
- [ ] 输入验证
- [ ] 没有硬编码密钥
- [ ] 认证/授权
- [ ] 没有SQL注入漏洞
- [ ] 没有XSS漏洞

### 性能
- [ ] 没有明显瓶颈
- [ ] 高效算法
- [ ] 适当的数据库查询
- [ ] 资源管理

### 测试
- [ ] 包含测试
- [ ] 良好的测试覆盖
- [ ] 测试可维护
- [ ] 测试了边缘情况

### 文档
- [ ] 代码自解释
- [ ] 需要时有注释
- [ ] 文档已更新
- [ ] 重大变更已记录

## 常见问题

### 反模式

**上帝类**:
```cpp
// 坏: 一个类做所有事情
class UserManager : public QObject
{
    Q_OBJECT
public:
    void createUser(const QString& name); // 创建用户
    void sendEmail(const QString& recipient); // 发送邮件
    void processPayment(double amount); // 处理支付
    void generateReport(); // 生成报告
    
private:
    QSqlDatabase m_db;
    QNetworkAccessManager* m_networkManager;
};
```

**魔法数字**:
```cpp
// 坏
if (user.age() > 18) {
    grantAccess();
}

// 好
constexpr int MINIMUM_AGE = 18;
if (user.age() > MINIMUM_AGE) {
    grantAccess();
}
```

**深度嵌套**:
```cpp
// 坏
if (isValid) {
    if (user.isAuthenticated()) {
        if (hasPermission) {
            if (resourceAvailable) {
                // 深度嵌套代码
            }
        }
    }
}

// 好 (提前返回)
if (!isValid) return;
if (!user.isAuthenticated()) return;
if (!hasPermission) return;
if (!resourceAvailable) return;
// 扁平代码
processRequest();
```

### 安全漏洞

**SQL注入**:
```cpp
// 坏
QString query = QString("SELECT * FROM users WHERE id = %1").arg(userId);
QSqlQuery q(query);

// 好
QSqlQuery q;
q.prepare("SELECT * FROM users WHERE id = ?");
q.addBindValue(userId);
q.exec();
```

**XSS**:
```cpp
// 坏 (Qt Widgets)
label->setText(QString("").arg(userInput));

// 好 (安全处理)
label->setText(QString("").arg(Qt::escape(userInput)));
```

**硬编码密钥**:
```cpp
// 坏
const QString API_KEY = "sk-1234567890abcdef";

// 好
const QString API_KEY = QSettings().value("api_key", "").toString();
// 或
const QString API_KEY = qgetenv("API_KEY");
```

## 最佳实践

1. **及时审查**: 不要让作者等待
2. **保持尊重**: 关注代码，而非人
3. **解释原因**: 不仅说错在哪里
4. **建议替代方案**: 展示更好的方法
5. **使用示例**: 代码示例使反馈更清晰
6. **选择战斗**: 专注于重要问题
7. **认可好的工作**: 正面反馈很重要
8. **先审查自己的代码**: 捕获明显问题
9. **使用自动化工具**: 让工具捕捉风格问题
10. **保持一致**: 对所有代码应用相同标准

## 使用工具

**代码检查器**:
- C++: clang-tidy, cppcheck, Qt Creator内置检查器
- JavaScript: eslint, prettier
- Go: golint, gofmt
- Rust: clippy, rustfmt

**安全**:
- CppCheck (C++)
- Bandit (Python)
- npm audit (Node.js)
- OWASP Dependency-Check

**代码质量**:
- SonarQube
- CodeClimate
- Codacy

## 参考资料

- [Google代码审查指南](https://google.github.io/eng-practices/review/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [整洁代码 by Robert C. Martin](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)

## 示例

### 示例1: 基本用法
```cpp
// 错误: 没有正确管理内存，可能导致泄漏
void processFile(const QString& fileName)
{
    QFile* file = new QFile(fileName);
    if (!file->open(QIODevice::ReadOnly)) {
        qDebug() << "无法打开文件";
        return; // 内存泄漏！
    }
    // 处理文件...
    delete file; // 如果函数提前返回，这部分不会执行
}

// 正确: 使用RAII原则自动管理资源
void processFile(const QString& fileName)
{
    QFile file(fileName);
    if (!file.open(QIODevice::ReadOnly)) {
        qDebug() << "无法打开文件";
        return; // 没有内存泄漏，file对象会自动析构
    }
    // 处理文件...
    // 无需手动delete，file对象在作用域结束时自动释放
}
```

### 示例2: 高级用法
```cpp
// 错误: Qt对象树管理不当，可能导致重复删除或内存泄漏
class BadWidget : public QWidget
{
    Q_OBJECT
public:
    BadWidget(QWidget* parent = nullptr) : QWidget(parent)
    {
        // 手动设置父对象，但可能在多线程中不安全
        m_button = new QPushButton("Click me", this);
        m_label = new QLabel(this);
        
        // 没有正确设置对象树
        m_worker = new WorkerThread(); // 没有父对象，需要手动删除
    }
    
    ~BadWidget()
    {
        // 不需要手动删除子对象，但需要删除m_worker
        delete m_worker; // 容易忘记或出错
    }
    
private:
    QPushButton* m_button;
    QLabel* m_label;
    WorkerThread* m_worker;
};

// 正确: 使用Qt的父子对象机制和智能指针
class GoodWidget : public QWidget
{
    Q_OBJECT
public:
    explicit GoodWidget(QWidget* parent = nullptr)
        : QWidget(parent),
          m_worker(std::make_unique()) // 智能指针管理
    {
        auto* layout = new QVBoxLayout(this); // 父对象为this
        
        m_button = new QPushButton("Click me", this); // 自动添加到对象树
        m_label = new QLabel("Status:", this);
        
        layout->addWidget(m_button);
        layout->addWidget(m_label);
        
        connect(m_button, &QPushButton::clicked, this, [this] {
            m_worker->processData();
        });
        
        // 无需手动内存管理，Qt对象树会处理
    }
    
    // 无需自定义析构函数，Q_OBJECT机制和智能指针会处理

private:
    QPushButton* m_button = nullptr;
    QLabel* m_label = nullptr;
    std::unique_ptr m_worker; // C++11智能指针
};
```
