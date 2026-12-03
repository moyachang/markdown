# Collection 和 List 差別

```java
List<UP4ProjectObserverJpaEntity> findByProjectIdIn(Collection<String> projectIds);
```

在 Java 集合框架中，`Collection` 是**最上層的集合介面**（`List`、`Set`、`Queue` 都是它的子介面）。兩者的核心差異在於：**`Collection` 只定義「一群元素」的基本共通能力；`List` 則在這個基礎上，加上了「順序性」與「索引存取」的契約**。

  

### 一、`Collection` 與 `List` 的主要差異

|**比較項目**|**Collection<E>**|**List<E>**|
|---|---|---|
|**階層定位**|集合體系的最頂層介面（`Map` 除外）|繼承自 `Collection` 的子介面|
|**元素順序**|**不保證**有固定順序（視實作而定，如 `HashSet` 無序）|**嚴格保有序**（元素放進去的先後順序會被記住）|
|**索引存取（`get(i)`）**|**沒有**索引概念，不能用第幾個直接拿|**支援**索引存取（`list.get(0)`、`list.set(1, val)`、`indexOf(...)`）|
|**重複元素**|視子介面而定（`Set` 不可重複、`List` 可重複）|**允許**重複元素（同一個物件可以出現多次）|
|**代表實作**|透過 `List`、`Set`、`Queue` 實作|`ArrayList`、`LinkedList`、`List.of(...)`|

### 二、為什麼 Repository 方法參數常寫成 `Collection<String>`？

看這行簽章：

```java
List<UP4ProjectObserverJpaEntity> findByProjectIdIn(Collection<String> projectIds);
```

這裡參數型別寫成 `Collection<String>` 而不是 `List<String>` 或 `Set<String>`，實務上有幾個很實際的好處：

  

1. **呼叫端更有彈性（不用為了配合簽章硬轉型）**
    
    - 呼叫端手上如果已經有 `Set<String>`（就像前面 `projectIds` 收集成 `Set`），或是 `List<String>`，都可以**直接傳進去**，不需要額外轉型或包一層。
        
2. **表達「我只在乎這是一批 ID，不在乎順序與索引」**
    
    - 在 SQL 的 `WHERE project_id IN (...)` 語意裡，查詢條件本質上是一群 ID 值，**通常不需要依賴傳入時的先後順序**（除非有特別做排序或後續比對順序需求）。寫成 `Collection<String>` 可以精準傳達「只要是集合就好」。
        
3. **降低實作耦合**
    
    - 方法內部通常只是把 `projectIds` 拿去做批次切分、判空（`isEmpty()`）或交給 Spring Data JPA / JDBC 產生 `IN` 參數，根本用不到 `list.get(0)` 這類 `List` 專屬方法；用較寬鬆的 `Collection` 介面，介面契約更乾淨。
        

### 三、什麼時候反而建議寫成 `List` 或 `Set`？

- **寫成 `List<String>`**：當**順序很重要**時（例如呼叫端傳入的 ID 順序必須保留，或方法內需要用 index 存取／切割）。
    
- **寫成 `Set<String>`**：當你想從**型別層面就暗示「傳進來的 ID 應該是不重複的」**，或是方法內會頻繁呼叫 `contains()` 做去重／比對時。
    

在像 `findByProjectIdIn(Collection<String> projectIds)` 這種批次查詢方法上，用 `Collection<String>` 是 Java 後端很常見、也滿好用的寫法。


----
如果所有更新入口都能在同一交易中維持一致，總覽直接使用 `UP4_PROJECT.OWNER_ID` 和 `MANAGER_ID` 是合理的。

但從目前程式碼來看，**還不能確認這個一致性有被保證**：`UpdateAFProjectTreeService` 可以更新 ORG 樹的固定職務人員，並同步 `UP4_PROJECT_ROL_MEM`，但這個流程沒有同步更新 `UP4_PROJECT` 的 owner／manager 欄位。固定職務雖然要求只能指派一人，也不代表那個人一定等於專案欄位中的人。

另外，實際的人員關係存在 **`UP4_PROJECT_ROL_MEM`**，不是 `UP4_PROJECT_ROL`；即使職務本身不變，換人時也需要更新關聯。

這不代表現有資料一定不一致，也可能有其他系統負責同步；只是目前看到的程式碼不足以保證。如果存在外部同步機制，仍需要確認它是否涵蓋組織樹更新這個入口。