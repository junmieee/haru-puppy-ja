<div align="center">
  
[![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fharu-puppy2024&count_bg=%23404040&title_bg=%23D77B3C&icon=&icon_color=%23E7E7E7&title=hits&edge_flat=false)](https://hits.seeyoufarm.com)

# **ハル子犬（Haru Puppy）** 🐶🗓️

</div>

[![ハル子犬 メイン画像](https://github.com/user-attachments/assets/2467e516-5525-4089-99dc-b55ac2605e6e)](https://haru-puppy-frontend.vercel.app)

## 1. サービス紹介 🐶

- 家族全員で子犬の一日を見守るアプリです🐾  
- 犬のケアにおける家族間のコミュニケーション不足・認識ズレを減らすことを目的としています。
- 日付・時間・担当者・メモを含む犬のスケジュールを、カレンダー画面から確認できます。
- ホーム画面では、週ごとの散歩回数、今日の排便回数、最後のシャンプー日、最後の健康診断日などのレポートを確認できます。
- 登録されたスケジュール設定に応じて、家族全員に通知が送信されます。

## ハル子犬 チームメンバー 👥

| **FE ジュンミ** | **FE ファン・ヘミョン** | **BE アン・セジュン** |
| :-----: | :-------: | :----: |
| <img width="180" alt="junmieee_profile_img" src="https://github.com/haru-puppy2024/.github/assets/87015026/c8d29dd3-1e40-499e-9089-396a47606d3f"> | <img width="180" alt="hyemyoung_hwang_profile_img" src="https://github.com/haru-puppy2024/.github/assets/87015026/9ab2c575-5328-4f71-ae6e-0515da170486"> | <img width="180" alt="asjjun_img" src="https://github.com/haru-puppy2024/.github/assets/87015026/d4e8a9c3-0120-4845-a9a0-932630ba88aa"> |
| **GitHub**: [junmieee](https://github.com/junmieee) <br> **blog**: [ブログ]() | **GitHub**: [CosmicLatte009](https://github.com/CosmicLatte009) <br> **blog**: [GitHubブログ](https://cosmiclatte009.github.io/blog/) | **GitHub**: [asjjun](https://github.com/asjjun) <br> **blog**: [ブログ]() |

## 2. 開発環境 & デプロイ URL 🔗

**[開発環境]**

- Front-End: Next.js, React-query, Recoil, Styled-components  
- Back-End: Java 17, Spring Boot, Spring Security, Spring Data JPA, Spring Scheduler, MariaDB, Redis

**[デプロイ URL]**

- URL: https://haru-puppy-frontend.vercel.app

## 3. 開発スケジュール 🗓

#### 期間 : 2024.04.15(月) ~ 2024.08 (進行中)

- プロジェクト会議 : 04.15(月) ~ 04.25(木)  
  - 🔗[APIドキュメント](https://www.notion.so/API-1db717659bc54f4ebceb410edbd9df79)・技術スタック検討

- 機能実装 : 04.26(金) ~ 08.nn()  
  - 🔗[スプリント](https://www.notion.so/Sprint-43750bc47db846898d2e6c53eb8dbde5)

## 5. 役割分担 👨‍👩‍👧‍👧

### [👩🏻‍💻 ジュンミ](https://github.com/junmieee)

- スプラッシュ画面、ログイン
- スケジュールメインページ、スケジュールチェックカード
- ホームレポート、散歩回数ランキング

### [🧑🏻‍💻 ファン・ヘミョン](https://github.com/CosmicLatte009)

- スケジュール作成・修正・削除
- 会員登録、招待ユーザーの会員登録、プロフィール編集
- メイト招待機能

### [👩🏻‍💻 アン・セジュン](https://github.com/asjjun)

- バックエンドサーバー開発・デプロイ

## 6. 実装機能 🛠

### 1) ログイン・会員登録

| ログイン | マイプロフィール | 犬プロフィール | ログアウト |
| :-------------: | :----------------: | :---------------: | :---------------: |
| ![ログイン](https://github.com/user-attachments/assets/77ef85f9-e8d6-41ca-9b98-6597ac635895) | ![マイプロフィール](https://github.com/user-attachments/assets/ebf3cd8a-9004-4a83-9619-855d7dffeeb2) | ![犬プロ필](https://github.com/user-attachments/assets/56441bf3-1303-484c-8cd1-fdaf906c915c) | ![ログアウト](https://github.com/user-attachments/assets/d271fae1-e76d-4bc6-ae16-325ad5d25877) |
| 初回接続時に表示される画面です。 | Kakao OAuthでログイン・会員登録が可能です。<br> 招待ユーザーはマイプロフィールを入力するだけで登録できます。 | ユーザープロフィールで画像・ニックネーム・役割を設定できます。 | 犬プロフィールでは画像・名前・誕生日・体重を入力できます。<br> 全項目入力後、会員登録が完了します。<br> 設定ページのログアウトからサインアウトできます。 |

### 2) ホームページ、スケジュールメイン

| ホーム | スケジュールカレンダー | スケジュールTODO | スケジュール詳細 |
| :-------------: | :----------------: | :---------------: | :---------------: |
| ![ホーム](https://github.com/user-attachments/assets/b4e99672-bc36-42e2-9dda-8f9244ded32c) | ![スケジュールカレンダー](https://github.com/user-attachments/assets/174003bb-d31e-4536-a996-34fbf3bc38c6) | ![TODO](https://github.com/user-attachments/assets/bf479e0e-6376-45b8-a4cb-602458b2684b) | ![詳細](https://github.com/user-attachments/assets/a428f8c6-418e-4438-bb24-cbde29eae19b) |
| 犬情報、メイト情報、レポート、週別散歩ランキングを確認できます。<br> 今日の排便回数も記録できます。 | カレンダーを月/週で表示し、スケジュール有無を確認できます。 | TODOカードから担当者・時間などを確認・編集できます。 | TODOカードをクリックすると詳細を確認できます。 |

### 3) スケジュール作成・修正・削除

| 新規作成 | 単一スケジュール修正 | 繰り返しスケジュール修正 | 削除 |
| :-------------: | :----------------: | :---------------: | :---------------: |
| ![新規作成](https://github.com/user-attachments/assets/49e22e57-49dc-491c-ae80-cda3963522a7) | ![単一修正](https://github.com/user-attachments/assets/525af6a8-87d0-47b9-9702-5ca93382bdaa) | ![繰り返し修正](https://github.com/user-attachments/assets/483d3abe-3d29-490a-9a15-432536195d38) | ![削除](https://github.com/user-attachments/assets/4557e29d-b8d6-45ee-b27c-a9bfc2299c69) |
| 担当者・日時・繰り返し・通知・メモなどを入力して新規スケジュールを作成できます。 | 単一スケジュールは内容を個別に編集できます。 | 繰り返しスケジュールは「今回のみ/今後すべて」から編集範囲を選べます。 | 削除時も「今回のみ/今後すべて」から選択できます。 |

### 4) 設定ページその他

| 設定 | プロフィール編集 | 犬プロフィール編集 | メイト招待 |
| :-------------: | :----------------: | :---------------: | :---------------: |
| ![설정](https://github.com/user-attachments/assets/d3b62fb1-a3e7-4032-b940-8dd6241f2b47) | ![내 프로필 수정](https://github.com/user-attachments/assets/be4b459a-14a1-4254-a988-d52c4195c086) | ![강아지 프로필 수정](https://github.com/user-attachments/assets/397edce4-8026-4e64-a4fe-10323b6059aa) | ![메이트 초대](https://github.com/user-attachments/assets/a14fd2aa-f35e-4fdc-94ca-b8d873d5a3c5) |
| 設定ページでは通知トグル・ログアウト・退会などの機能を利用できます。 | プロフィールの編集が可能です。 | 犬プロフィールの編集が可能です。 | 一緒にケアを行うメイトを招待できます。 |

## 7. 残タスク（TODO）

- [ ] 退会時のエラー修正  
- [ ] 通知設定トグル機能  
- [ ] 通知ページのデータフェッチ  
- [ ] フォーム処理リファクタリング（react-hook-form, valibot）  
- [ ] Ariakit UI導入によるアクセシビリティ改善  

## 8. Lessons Learned & Special Points

### 1) 技術面

- SSR / CSR の適切な適用と動的ルーティング実装  
- 破壊的変更を防ぐヘッドレスコンポーネント設計  
- フォーム処理コードの効率化  

### 2) チームコミュニケーション

- 🔗[Notionページ](https://www.notion.so/4ecd16d0c33d4bed9a06e3ba2d478406)
- Issue・Pull Requestに必要な説明を明確に記載  
- 毎週 Google Meet による定例ミーティング  

