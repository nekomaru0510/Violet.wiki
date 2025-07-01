# コミットルール

## 言語

原則、英語のみでコミットメッセージを記載。

若干適当でも構わないし、翻訳サイトを活用するのもOK。

## コミット粒度

1コミット1目的を推奨。

コミットタイプに悩まないように。

## コミットメッセージ

フォーマット：
`<Type>: #<Issue Number> <Title>`

e.g. feat: add logging feature. 

※ Issueとして挙がっているものは、Issue Number必須

Type一覧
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