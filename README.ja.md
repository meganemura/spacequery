# 🪐 spacequery

[English](README.md)

spacequery は、開発マシンの現在の状態をコーディングエージェントがまとめて把握できるようにする。
git、GitHub、プロセス管理、ターミナルセッション、worktree の各ツールを個別に使っても、わかるのはそれぞれの担当範囲だけだ。
ファイルの編集、サーバーの起動、プルリクエストの作成、作業の引き継ぎに先立ち、誰が何のためにマシンやリポジトリを使っているのかを知る必要がある。

spacequery は実行のたびにメモリ上に SQLite データベースを作り、各情報源から読み取った行を結合して結果を表示し、終了する。
各情報源をプロバイダーと呼ぶ。
たとえば herdr、git、ghq、mise、Homebrew、gh、Docker、lsof、polylinedb、セッションの記録、headsign のファイル、runtag のジョブファイル、firstlight の実行状態が該当する。
情報は読み取るだけで、元の状態は変更しない。

```sh
spacequery here
spacequery work
spacequery in-dir --tsv
spacequery agents-with-sessions
spacequery watch in-dir --until empty
spacequery doctor
spacequery --help
```

## ターミナルでの閲覧

`spacequery ui` でターミナルに Tables、Queries、Reports を開く。
Reports には `spacequery work` と同じセクションが並ぶ。
列や SQL を確認し、関連するテーブルやクエリをたどってから、`r` を押すとデータを取得できる。
結果にはプロバイダーの状態と観測時刻も含まれる。
詳しくは[キー操作と対象範囲のルール](skills/spacequery/references/ui.md)を参照。

## 最初の使い方

リポジトリで作業を始める前に、この command を実行する。

```sh
spacequery here
```

`here` は 1 つのリポジトリについての report である。
同じリポジトリにいる他のエージェント、現在の git state、linked worktree、branch の pull request、listening port、local process、Docker container と port、mise tool、未完了の project issue、headsign workflow state を示す。
エージェントはその結果から次の行動を選べる。

- 他のエージェントが同じリポジトリで作業していれば待つ。
- 誰もいない worktree を使うか、使用中の worktree を避ける。
- 編集や review の前に dirty file に気付く。
- local server が使っている port を避ける。
- リポジトリに結び付いた container や Docker-published port を見る。
- check を走らせる前に、このリポジトリの missing tool を見る。
- 作業を続ける前に open issue と workflow state を読む。
- merge を求める前に pull request の failing check を見る。

エージェントを列挙する query は、既定で呼び手自身を除く。
pane の中にいるエージェントにとって、`spacequery here` と `spacequery in-dir` は「他に誰がここにいるか」という意味になる。
この性質により、結果を gate として使える。

```sh
spacequery here --expect-empty --strict
```

`here` では、`--expect-empty` は `agents` section を検査する。
`--strict` は、答えなかった provider があれば失敗する。

## エージェントに向いている理由

エージェントには画面より構造化された事実が要る。
spacequery は既定で JSON を返すので、エージェントは terminal text を parse せずに rows、sections、provider status、解決済みの caller identity を読める。
人間が小さな表で見たいときは TSV も使える。

エージェントは、道具をまたぐ問いを必要とすることが多い。
git は checkout が dirty かを言える。
herdr はどの pane でエージェントが動いているかを言える。
gh は branch の check が落ちているかを言える。
spacequery はそれらの事実を repository root で結合するので、`agents-in-dirty-repos`、`failing-checks-with-agents`、`idle-worktrees`、`servers-with-agents` は直接呼べる query になる。

エージェントは、問いに必要な分だけ払えばよい。
query が読む table から、読み込む provider が決まる。
`tools-in-dir` は GitHub を呼ばない。
`review-requests` は `git status` を走らせない。
ad hoc SQL と user query file も同じ provider 解決を使う。

エージェントには、観測が不完全だったかどうかも必要である。
呼び出しごとに空の database から始めるので、古い cache はない。
JSON envelope は、実行した provider ごとに `source`、`ok`、`observed_at`、`ms`、`error` を持つ `providers` を含む。
provider が失敗した場合、その table は空になり、provider row が失敗を示す。
失敗した provider の隣にある空の rows は「ない」ではなく「分からない」と読む。
結果が不完全に見えるときは、`spacequery doctor` が組み込み provider の答えを点検する。
report の読み方は skill にある。

report は section ごとの信頼情報も返す。
`here` は `sections`、`section_status`、report level の `providers` を返す。
それぞれの `section_status` は、その section が直接読む provider と、それらが答えたかを示す。
`--scope agents` や `--scope all` で範囲を広げたときは、report level の `providers` も読む。
root の列挙が別の provider に依存することがあるためである。

エージェントには、動く瞬間に読む手順も要る。
その workflow は [skills/spacequery/SKILL.md](skills/spacequery/SKILL.md) にある。
README は入口である。
spacequery が何で、なぜ役に立ち、どう導入し、次に何を読むかを説明する。

## 必要なもの

Node 24.10 以降が必要だ。
ビルド時と任意の SQL の解析時に `node:sqlite` の `setAuthorizer` を使うためである。

調べたいツールを `PATH` に追加する。
対象は `herdr`、`git`、`ghq`、`mise`、`brew`、ログイン済みの `gh`、`docker`、`lsof`、`pd` で、`bd` は旧来の beads クエリを明示的に指定した場合にだけ使う。
`spacequery --help` は簡易一覧を、`spacequery --help --all` は有効なクエリの全一覧を表示する。
`beads`、`brew`、`firstlight`、`headsign`、`polylinedb`、`runtag` は `~/.config/spacequery/config.json` で有効にするまで一覧には表示されないが、名前を指定すれば実行できる。
headsign はファイルから読み取るため、`PATH` にコマンドを追加する必要はない。
セッション情報は `~/.claude` と `~/.codex` の記録から取得する。
ペインとセッションを関連付けるには、herdr の Claude Code 連携と Codex 連携が必要だ。

[runtag](https://github.com/meganemura/runtag)（[npm](https://www.npmjs.com/package/runtag)）が記録したジョブは `$XDG_DATA_HOME/runtag/jobs/`（既定では `~/.local/share/runtag/jobs/`）から読み取る。
[firstlight](https://github.com/meganemura/firstlight)（[npm](https://www.npmjs.com/package/firstlight)）がチェックの実行ごとに書き込む状態は `$XDG_STATE_HOME/firstlight/`（既定では `~/.local/state/firstlight/`）から読み取る。
`running-checks` で稼働中の監視プロセスのもとで実行中のチェックを、`latest-check-runs` でリポジトリごとの直近の結果を確認できる。

## runtag job を待つ

[runtag](https://github.com/meganemura/runtag)（[npm](https://www.npmjs.com/package/runtag)）が command を記録し、job file を書く。
導入は `npm i -g runtag` である。
spacequery はその file を読み、待つ。

```sh
runtag exec --detach --cwd <repo> -- <cmd>...
spacequery watch runs-in-dir --root <repo> --until status=exited
runtag status <id>
```

`runs-in-dir` は、`repo_root` または `cwd` が `<repo>` そのものか、その中にある job を返す。
`status` は `running` か `exited` である。
file が `running` のまま supervisor pid が死んでいる job は `running` のまま残る。`orphan` は 1、`exit_code` は null である。
その row は `--until status=exited` を満たさない。
watch が 0 で終わったあと、`exit_code` は `runtag status <id>` で読む。
jobs directory が無いときは空の答えである。`runtag` を有効にしたとき、`spacequery doctor` はその欠如を答えありと報告し、directory を読めないときや job file が parse できないときは失敗と報告する。無効のときは doctor は `runtag` を読み込まず `disabled_providers` に載せる。

provider が無いとき、spacequery は偽の行を作らない。
空の table と、失敗を示す `providers` row を返す。

## 導入

```sh
npm install -g spacequery
```

`spacequery` は npm に公開されている。

checkout から導入するときは次のとおり。

```sh
npm install
npm link
spacequery --help
```

link しない場合も、checkout で `node cli.ts <query>` が動く。

この機械のエージェントに skill を渡す。

```sh
gh skill install meganemura/spacequery spacequery --scope user --agent claude-code
gh skill install meganemura/spacequery spacequery --scope user --agent codex
```

## 次に読むもの

| 必要なこと | 読むもの |
| --- | --- |
| エージェントが動く前に従う workflow | [skills/spacequery/SKILL.md](skills/spacequery/SKILL.md) |
| query name、parameter、report section、column | [queries.md](skills/spacequery/references/queries.md) |
| JSON envelope、`providers`、`section_status`、flag、`me`、exit code | [output.md](skills/spacequery/references/output.md) |
| provider の JSON name と状態源 | [providers.md](skills/spacequery/references/providers.md) |
| dispatch 前の roster と quota の読み方、必要な環境 | [quota.md](skills/spacequery/references/quota.md) |
| ad hoc SQL や user query のための provider table | [tables.md](skills/spacequery/references/tables.md) |
| `~/.config/spacequery/queries/` の user query file | [user-queries.md](skills/spacequery/references/user-queries.md) |

## 設計

設計の記録は [docs/](docs/README.md) にある。
fresh database、read-only behavior、provider freshness、selective loading、call log、Docker observation、report model を説明している。

## ライセンス

MIT
