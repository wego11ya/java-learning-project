# Java 學習計劃 - 完整版 📚

## **第一階段：Java 核心語法基礎 (建立穩固地基)**

### **1. 環境與第一個程式**
- [x] 安裝 JDK (Java Development Kit) 與 IDE (IntelliJ IDEA)
- [ ] 成功撰寫並執行第一個程式：`Hello, World!`，了解 `main` 方法的意義
- [ ] 了解編譯過程：`.java` → `javac` → `.class` → `java` 執行

### **2. 變數、資料型態與運算子**
- [ ] 掌握 8 種基本資料型態 (`int`, `double`, `boolean`, `char`, `byte`, `short`, `long`, `float`)
- [ ] 掌握 `String` (字串) 的基本使用
- [ ] 熟悉算術、比較、邏輯運算子
- [ ] 了解型別轉換（隱式轉換 vs 顯式轉換/強制轉換）

### **3. 流程控制**
- [ ] 掌握 `if-else` 與 `switch` 條件判斷
- [ ] 掌握 `for`, `while`, `do-while` 迴圈
- [ ] 了解 `break` 和 `continue` 的使用

### **4. 方法 (Methods) 基礎**
- [ ] 方法的定義：回傳型別、方法名稱、參數列表
- [ ] 了解參數傳遞機制（基本型態是值傳遞、物件是引用傳遞）
- [ ] 掌握方法重載（Overloading）：相同方法名稱但不同參數
- [ ] 區分靜態方法 vs 實例方法

### **5. 陣列 (Array)**
- [ ] 會宣告、建立與初始化固定大小的陣列
- [ ] 了解陣列是大小**固定**的，這是它與 `List` 的最大區別
- [ ] 掌握多維陣列（二維陣列）的使用
- [ ] 使用增強型 for 迴圈（for-each）遍歷陣列

**💡 第一階段小專案：** 實作簡單計算機或猜數字遊戲

---

## **第二階段：物件導向程式設計 (OOP) (Java 的靈魂) 🧠**

### **6. 類別 (Class) 與物件 (Object)**
- [ ] 了解類別是藍圖，物件是實體
- [ ] 會在類別中定義屬性 (Fields) 與方法 (Methods)
- [ ] 會使用 `new` 關鍵字建立物件，並透過物件呼叫方法
- [ ] 了解記憶體中的堆積（Heap）與堆疊（Stack）

### **7. 建構函式 (Constructor) 與 `this`**
- [ ] 了解建構函式是在 `new` 物件時被呼叫的特殊方法
- [ ] 掌握如何使用 `this` 關鍵字代表「目前的物件」
- [ ] 了解建構函式重載和建構函式鏈（Constructor Chaining）

### **8. static 關鍵字深入理解**
- [ ] 靜態變數（類別變數）vs 實例變數
- [ ] 靜態方法 vs 實例方法的使用時機
- [ ] 靜態區塊（Static Block）的執行時機
- [ ] 了解為何 `main` 方法必須是 static

### **9. 存取修飾符 (Access Modifiers) 完整理解**
- [ ] `private`：只能在同一類別內存取
- [ ] `protected`：同一套件或子類別可存取
- [ ] `public`：所有地方都可存取
- [ ] 預設（package-private）：同一套件內可存取

### **10. 物件導向三大特性**
- [ ] **封裝 (Encapsulation)：**
    - 使用 `private` 隱藏資料
    - 提供 `public` 的 Getter/Setter 方法來存取
    - 了解封裝的意義：保護資料、降低耦合
- [ ] **繼承 (Inheritance)：**
    - 使用 `extends` 讓類別繼承父類別
    - 了解 `super` 關鍵字的使用
    - 掌握 `@Override` 方法覆寫
    - 了解 Java 只支援單一繼承
- [ ] **多型 (Polymorphism)：**
    - 了解「父類別參考可以指向子類別物件」
    - 掌握向上轉型（Upcasting）和向下轉型（Downcasting）
    - 了解動態綁定（Dynamic Binding）

### **11. 抽象類別與介面**
- [ ] **抽象類別 (Abstract Class)：**
    - 了解抽象方法和抽象類別的概念
    - 何時使用抽象類別 vs 一般類別
- [ ] **介面 (Interface)：**
    - 了解介面是完全抽象的「合約」
    - 掌握 Java 8 後的 default 方法和 static 方法
    - 了解類別可以實作多個介面（解決單一繼承限制）
    - 抽象類別 vs 介面的選擇時機

**💡 第二階段小專案：** 設計圖書管理系統（運用 OOP 概念）

---

## **第三階段：Java 核心 API 與資料結構 (實用工具箱) 🛠️**

### **12. String 類別深入理解**
- [ ] String 的不可變性（Immutability）及其好處
- [ ] String Pool 概念和記憶體優化
- [ ] String vs StringBuilder vs StringBuffer 的差異和使用時機
- [ ] 常用 String 方法：`split()`, `substring()`, `indexOf()`, `replace()` 等

### **13. 包裝類別 (Wrapper Classes)**
- [ ] 基本型態對應的包裝類別（Integer, Double, Boolean 等）
- [ ] 自動裝箱（Autoboxing）和拆箱（Unboxing）
- [ ] 了解為何需要包裝類別（泛型、集合框架）

### **14. 集合框架 (Collections Framework)**
- [ ] **Collection 介面體系結構概覽**
- [ ] **List 介面（有序、可重複）**
    - [ ] `ArrayList`：動態陣列實作，隨機存取快
    - [ ] `LinkedList`：鏈結串列實作，插入刪除快
    - [ ] 常用方法：`.add()`, `.get()`, `.remove()`, `.size()`, `.contains()`
    - [ ] 了解 List vs 陣列的使用時機
- [ ] **Set 介面（無序、不可重複）**
    - [ ] `HashSet`：基於雜湊表，查詢快速
    - [ ] `TreeSet`：有排序功能
    - [ ] 了解 equals() 和 hashCode() 的重要性
- [ ] **Map 介面（鍵值對）**
    - [ ] `HashMap`：最常用的 Map 實作
    - [ ] `TreeMap`：有排序功能的 Map
    - [ ] 常用方法：`.put()`, `.get()`, `.containsKey()`, `.keySet()`, `.values()`
    - [ ] 使用 `Map<String, Object>` 模擬 JavaScript 物件

### **15. 例外處理 (Exception Handling)**
- [ ] 了解 Exception 階層結構
- [ ] 掌握 `try-catch-finally` 語法
- [ ] Checked Exception vs Unchecked Exception
- [ ] 使用 `throw` 和 `throws` 關鍵字
- [ ] 自訂例外類別

### **16. 泛型 (Generics) 基礎**
- [ ] 了解泛型的目的：型別安全和程式碼重用
- [ ] 使用泛型集合：`List<String>`, `Map<String, Integer>`
- [ ] 簡單的泛型類別和方法

**💡 第三階段小專案：** 學生成績管理系統（運用集合框架和例外處理）

---

## **第四階段：銜接現代後端開發 (邁向實戰) 🚀**

### **17. 輸入輸出 (I/O) 基礎**
- [ ] 了解 Stream 概念
- [ ] 檔案讀寫操作（FileReader, FileWriter, BufferedReader）
- [ ] try-with-resources 語法

### **18. 設計模式初探**
- [ ] 單例模式（Singleton Pattern）
- [ ] 工廠模式（Factory Pattern）
- [ ] 策略模式（Strategy Pattern）
- [ ] 了解「面向介面編程」的實踐

### **19. Java 8+ 現代特性入門**
- [ ] Lambda 表達式基礎
- [ ] Stream API 簡介
- [ ] Optional 類別的使用

### **20. 準備進入框架學習**
- [ ] 了解什麼是框架（Framework）
- [ ] Maven/Gradle 建構工具簡介
- [ ] 準備學習 Spring Boot

**💡 第四階段小專案：** 簡單的檔案管理系統或待辦事項應用程式

---

## **學習建議與資源 📖**

### **練習平台：**
- LeetCode Easy 題目（Java）
- HackerRank Java 基礎練習
- CodingBat Java 練習題

### **視覺化工具：**
- Java Visualizer（理解記憶體運作）
- IntelliJ IDEA 的 Debug 模式（追蹤程式執行）

### **學習節奏：**
- 每個主題配合 2-3 個小練習
- 每週至少寫 3-5 題程式練習題
- 定期回顧和重構之前寫的程式碼

### **重要提醒：**
- 理論 30% + 實作 70% 的比例
- 遇到錯誤時，先嘗試自己解決，培養 Debug 能力
- 建立自己的程式碼筆記和範例庫

這個更新版的計劃涵蓋了 Java 基礎學習的完整路徑，按部就班學習可以打下紮實的基礎！