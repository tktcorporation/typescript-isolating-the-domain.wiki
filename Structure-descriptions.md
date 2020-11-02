# Responsibilities description

# Domain

- 業務の関心ごと、業務ロジックを実装する
- 関心ごとが異なれば、重複したフィールドを持っても構わない

## 検索、登録

- 機能ではなく、ひとつのコアドメインとして捉える（こともできる）
- (検索を業務ロジックとして捉えるのであれば、ドメイン層にリポジトリを注入することにもなりかねないのでは…？)

# Application

- 業務の実行を担当する
- 業務ロジックは置かない

## Repository

- 同一トランザクションで行われる DB への操作の最小単位
- ここの呼び出しで DB の整合性が壊れることはない
- Domain 単位で永続化を行う

## Service

- 最小業務単位の操作

### Record Service

- Write 操作に関するものを置く

### Query Service

- Read 操作に関するものを置く

## Coordinator

- 複数 Service にまたがった処理を実行する場合は Coordinator を経由して呼び出す

# Infrastructure

- Domain と外部との接続を担当する

## DataSource

- Repository の実装クラス

## Mapper

- DB への操作の最小単位
- 呼び出しによって、DB 側の整合性が壊れる可能性がある

## Data Access Object

- Mapper の実装クラス