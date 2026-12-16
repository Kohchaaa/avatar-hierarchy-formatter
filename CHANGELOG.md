# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.1.0] - 2026-12-17

### Added
- オブジェクトの左側にアイコンが表示されるように（アバタールート、Armature、Hips、Head、素体、衣装、Light、GestureManager、FaceEmo）
- オブジェクトアイコンを右クリックして手動でアイコンを変更できるように
- `Assets/AvatarHierarchyFormatter/Icons` に画像を置くと、自分で用意したアイコンも使えるように
- オブジェクトアイコンのサイズや色を設定できるように
- 手動で設定したアイコンを、開いているシーンの分だけ・全部まとめて削除できるように
- 「アバター外にも表示」の設定を追加して、アバター以外のオブジェクトにも機能が表示されるように
- コンポーネントアイコンのクリックで有効/無効を切り替えたときにUndoできるように

### Changed
- キャッシュを表示されている行の分だけ作るように変更
- 区切り線の見た目を調整
- 依存関係にVRChat Avatars SDK（3.10.2以上）を追加

### Fixed
- コンポーネントアイコンのグループで有効/無効を切り替えるとき、先頭のコンポーネントの状態しか見てなかった問題を修正
- コンポーネントアイコンのMAのグループが、MA以外のコンポーネントにも反応してた問題を修正
- テーマカラーをデフォルトに戻したとき、透明度が消えてた問題を修正
- ツリーの線、アクティブ状態切替ボタン、エディターオンリートグルの設定の一部が保存されてなかった問題を修正


## [0.0.3] - 2026-06-25

### Added
- Prefab編集中でもでも機能が表示されるように
- アバタールートの区切り線の設定ができるように
- 将来オブジェクトに描画するアイコンデータを追加