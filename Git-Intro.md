# BOOK
- https://git-scm.com/book/zh-tw/v2

# Git 基礎操作流轉圖
- 這是最經典的 Git 工作流，描述了從修改檔案到正式提交的過程。

```mermaid
graph LR
    A[工作目錄 <br/>Working Directory] -- "git add" --> B[暫存區 <br/>Staging Area]
    B -- "git commit" --> C[本地倉庫 <br/>Local Repo]
    C -- "git push" --> D[遠端倉庫 <br/>Remote Repo]
    
    D -- "git pull" --> A
    C -- "git checkout/switch" --> A

    
```

# 分支 (Branch) 的概念
- Git 讓協作變強大的原因在於「分支」。你可以把它想像成專案的平行時空。

```mermaid
gitGraph
    commit id: "初始提交"
    commit id: "完成基礎架構"
    branch feature-login
    checkout feature-login
    commit id: "設計登入介面"
    commit id: "串接 API"
    checkout main
    merge feature-login
    commit id: "發布 v1.0"
```

# 多分支的情況

```mermaid
graph LR
    Main((Main Branch)) --> BranchA[A: 登入功能分支]
    Main --> BranchB[B: 購物車功能分支]
    
    BranchA -- PR & Review --> Main
    BranchB -- PR & Review --> Main
    
    style Main fill:#f96,stroke:#333,stroke-width:4px
```