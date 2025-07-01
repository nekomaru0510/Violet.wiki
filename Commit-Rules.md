# コミットルール

## 言語
基本的に英語でコミットメッセージを記載。
翻訳サイトを活用するもは可とする。

## コミット粒度
1コミット1目的を推奨。
コミットタイプに悩まないように。
例) リファクタリングとバグ修正は分ける

## コミットメッセージ

フォーマット：
<Type>: #<Issue Number> <Title>

e.g. feat: add logging feature. 

※ Issueとして挙がっているものは、Issue Number必須

tType一覧
```
    feat: A new feature
    fix: A bug fix
    docs: Documentation only changes
    style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
    refactor: A code change that neither fixes a bug nor adds a feature
    perf: A code change that improves performance
    test: Adding missing or correcting existing tests
    chore: Changes to the build process or auxiliary tools and libraries such as documentation generation
```