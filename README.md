# LLM-Driven Shift Management Agent (AI駆動型・シフト管理システム)

## 📖 Overview
「スケジュール管理における転記コスト（Friction）を極限までゼロにする」をコンセプトに開発・運用中のシフト管理システム。

複数人のシフトが羅列されたアナログな「シフト表（画像）」から、**自分の担当箇所のみ**をピンポイントで抽出・デジタル化するためにLLM（Gemini）を採用。
**非構造化データ**（画像）を、AIが視覚的に解析して**構造化データ**（日時）に変換し、Google Calendar APIを通じて即座に同期するパイプラインを構築しました。

## 🛠 Tech Stack
- **Interface (LUI):** Gemini (Mobile/Web)
- **Logic Engine:** Gemini 1.5 Pro (Vision)
- **Data Processing:** Python 3.x (Row-Level Filtering, DateTime Logic)
- **Integration:** Google Calendar API
- **Architecture:** Serverless / Event-Driven Pipeline

## 🏗 System Architecture
本システムは、ユーザーがコードを書くのではなく、AIエージェント自体を「入出力および計算モジュール」として定義し、オーケストレーションを行う設計を採用しています。

1.  **Input:** ユーザーが「シフト表の画像」と「バイト先名（コンテキスト）」を送信。
2.  **Vision & Identification:**
    * **行特定 (Row Identification):** 画像内の多数の氏名リストから、ユーザー名（岩元）が含まれる行または列を自動探索・特定。
    * **日時抽出:** 特定した行と日付ヘッダーをクロスリファレンスし、勤務日時を抽出。
3.  **Validation:** 「2026年」などの年またぎ処理や、不正な時間形式をPythonロジック側で検証・補正。
4.  **Execution:** Google Calendar APIを実行し、スケジュールを確定・登録。

## 🚀 Key Features
### 1. Context-Aware Filtering (自分だけのシフトを抽出)
単なるOCRだと、他人のシフトまで誤って読み込んでしまいます。
本システムは、LLMが視覚的な構造（行と列の関係）を理解し、「多数のスタッフの中から『自分』の名前を探し出し、その行の時間だけを抽出する」という人間同様の認知処理を実装しています。

### 2. Frictionless Entry (入力コストの最小化)
「カレンダーアプリを開く」「自分のシフトを目で追う」「転記する」という全てのコストを排除。
画像をチャットに投げるだけで、AIが正確な日時オブジェクトを生成し、全てを自動登録します。

### 3. Integrated Life Management
家計簿システム（別プロジェクト）との思想的統合を実現。将来的には、登録されたシフト時間から「概算給与」を自動算出し、家計簿システムの「収入見込み」へ自動連携するエコシステムの構築を目指しています。

## 💬 Dev Logs (System Behavior Proof)
本システムの挙動を示す実際の運用ログ（抜粋）です。
**多人数が記載された表**からの**特定個人のフィルタリング処理**が確認できます。

<details>
<summary><strong>▼ Click to expand: ログを見る（行特定と抽出）</strong></summary>

### Case 1: 複数人の名前があるシフト表からの抽出
**User:** *[画像添付]* 「孫三郎のシフトです」
**System (AI):**
> **視覚解析・推論（Vision Processing）**
> * **対象特定 (Person):** リスト内 4行目に "岩元" を検知。他の行（田中、鈴木etc）をDiscard。
> * **日時抽出:** 4行目のデータと日付ヘッダーを照合し、以下を抽出。
>   - 2/7 (土): 19:00 - 23:00
>   - 2/14 (土): 18:00 - 22:00
>
> **Action:** Google Calendar APIへ以下をRequest
> `BatchCreate([Events...])`
>
> **Result:**
> ✅ 2/7 19:00 [バイト]孫三郎
> ✅ 2/14 18:00 [バイト]孫三郎
> 登録完了しました。他の方のシフトは除外しています。

</details>

## 🔮 Future Roadmap
- [x] 画像認識とGoogle Calendar APIの連携（運用中）
- [x] **特定個人の行抽出・フィルタリング機能**
- [ ] 給与概算の自動計算モジュールの実装
- [ ] 家計簿システム（Income Database）とのAPI連携

## 👤 Author
**Kouki Iwamoto**
Information & Electrical Engineering Student / Kumamoto Univ.
- Focus: AI-Driven Development, Product Management (PdM)
- Status: **Looking for Summer Internship (2028 Grad)**

