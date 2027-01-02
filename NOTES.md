# 作業メモ

作業の約束事・情報源の制限・いま決まっていないこと・最近やったことは、**HAITO側のメモにまとめてある**。
最初に `../haito-dashboard/NOTES.md`(同じフォルダに無ければ https://github.com/uni-lab11/haito-dashboard/blob/main/NOTES.md)を読むこと。

このリポジトリ固有の点:
- `fin/N.json` は `tools/edinet_fin.py` が有報から作る。読み方を直したら `python3 tools/edinet_fin.py refetch --days 400 --codes コード,コード` で入れ直す(別の手順で足した値は消さない)。
- データを変えたら `python3 tools/check_data.py --haito ../haito-dashboard/index.html` で正解値(`tests/golden.json`)と照合してから公開する。
- 予備軍の判定は `tools/edinet_fin.py` の `candidate()`(6つの組み合わせ、★★/★)。
- irPrices の予想配当には入れた日時 fd を持たせる(storePrice。株価だけの入れ直しでは変えない、探すタブも f・fd・e を残す)。HAITO と食い違ったら fd の新しいほうを使う(HAITO の NOTES の「1株配当の入れ方と食い違いのそろえ方」)。
- 探すタブ: 業種の絞り込みに「景気敏感の業種/ディフェンシブの業種」(値は @景気敏感 など、区分は HAITO の業種の区分の既定と同じ DEFENSIVE)。並べ方に「総合利回り(優待込み)が高い順」(totalOf = 利回り + 優待がもらえる一番少ない株数での優待利回り。株価を入れた会社だけ、ほかは後ろ)。利回りの行に優待込みの総合利回りも出す。
- 配当方針の変化: 週次更新(cmd_update)で新しい期の有報に替えるとき、前の期にあった累進配当・DOEが無くなったら polgone {t, was(前の期末), q(前の期の文), doc}、新しく出てきたら polnew を付け、history/policy-changes.json に足していく(note_policy_change。両方の期で配当政策を読めたときだけ。読み方を直した読み直し refetch では比べず、印は残す)。チェックシートは配当性向の行の配当政策の欄に「⚠ 前の期の有報にあった○○の記載が最新の有報で見つかりません」を出す。
- チェックの株価の欄の横に「IR BANK ↗」(irbank.net/コード)。リンクだけで、数字は取り込まない。
- Yahooの参考指標の株価: PER×EPSが配当÷利回りと1%以上食い違えば使わない(三菱HCキャピタルは12.09×90.62=1,096円だが実際は1,348.5円)。そのときは最低購入代金÷単元株数(利回りと合えば)、無ければ配当÷利回り(概算)。
- 新しい版のお知らせ・保存の失敗・画面のエラーを下に固定のお知らせで出す(window.irNotice、.app-notice。HAITO の NOTES の「弱点の手当て」と同じ仕組み)。
- HAITO の内蔵データは index.html から data.js に分かれた。check_data.py・edinet_fin.py は read_haito() で、--haito に index.html を渡されても隣の data.js を一緒に読む(ワークフローはそのまま)。
- GitHub のユーザー名を uni-lab11 に変えた(2026-12)。公開URLは https://uni-lab11.github.io/ir-check/。og・SHARE_URL・ワークフローの相手リポジトリ(uni-lab11/haito-dashboard)を新しい名前に。
- 変更はまず `staging` ブランチへ(試し用サイト https://uni-lab11-test.github.io/ir-check/ に、staging-notify.yml の合図で1〜2分で出る)。本番の main へは「本番に反映して」と言われてから。詳しくは HAITO の NOTES の「作業のやり方」の3。
- 「探す」の並べ方に「重要項目(★)がすべて基準内を先に」: 選んだときに全社の fin/*.json を読み、チェックと同じ判定(starsOfRec: scoreRecord → 各★項目の field.judge。業種で判定しない項目は数えない。有報の値だけで、会社予想・株価・手で変えた値は入れない)で◎○の数を出す(window.irStarsOf)。すべて◎○の会社を先に、その後は◎○の多い順。各行に「重要項目(★) 4/4 基準内」の印、上に「すべて基準内 ○社」。8銘柄でチェック画面の「重要項目 ○/○」と一致を確認。
- 週次更新が 2026-11-30 から止まっていた(数字の点検で正解値と食い違い): 正解値が前の期のままだった。414A オーバーラップHD は2026年8月期の有報 S100ZK98 で連結EPS 79.90円、3176 三洋貿易は2026年9月期の有報 S100ZPI5 で1株配当55円(中間30円は分割前・期末25円は分割後)→分割後で40円。tests/golden.json を新しい期の値に直した(2027-01)。新しい期の有報が出ると正解値も古くなるので、点検で止まったらまず書類で確かめて直す。
