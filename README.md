# MAC RDMA Research · MacMesh

[全50編のレポートを読む / Read the report (PDF, 225 pages)](MAC-RDMA-01-50.pdf) · [共同研究に参加する / Join the discussion](https://github.com/shopend/mac-rdma-research/issues/1)

**Thunderbolt 5のケーブルを1本から2本に増やすと、どのサイズの通信から速くなるのか。** この問いを出発点に、Mac間のRDMA通信、MLXとJACCLの実装、GPT-OSS 120Bの分散推論を調べています。

数値はソースコードの調査、CPU上での実験、模擬通信と試算に基づきます。**複数のMacをつないだ実測はこれからです。** 例えばPart 50の8台構成では、2,048位置、各線8 GB/s、72回の集約で、ホストの片方向上限を変えると並列リングの効果が変わります。

| ホスト上限 / Host cap | リング1周 / Single ring | 2周並列 / Parallel rings |
| --- | ---: | ---: |
| 16 GB/s | 104.130 ms | 104.130 ms |
| 24 GB/s | 104.130 ms | 71.100 ms |

この表は通信時間の試算です。モデルの演算時間は含みません。4ポートの実効帯域と、両経路が同時に使える条件を確かめる必要があります。

**読んで気になった箇所があれば、[募集Issue](https://github.com/shopend/mac-rdma-research/issues/1)にPart番号と疑問を一言お寄せください。** 文献の照合、計算の検算、実機での比較、反例や失敗例を歓迎します。機材なしでも参加できます。

## 読みたい箇所へ / Reading guide

| PDFページ / Pages | Part | 内容 / Topic |
| ---: | --- | --- |
| 2 | — | 読者と検証したい3つの問い / Three open questions |
| 3–16 | 01–50 | 日英の技術要約と出典 / Bilingual summaries and references |
| 17–49 | 33–36 | Thunderbolt 5、MLX・JACCL、配線、分割 / Transport, topology and sharding (EN) |
| 50–204 | 37–47 | FP16・BF16、MoE、KVキャッシュとトークン分岐 / Numerical stability and generation (EN) |
| 205–225 | 48–50 | 4台メッシュ2組、方式切替、4ポート競合 / Two four-node meshes, switching and port contention (JA) |

Part 01〜32は技術要約で、26と28の改訂分を統合しました。詳細版18編はPDFのしおりから開けます。公開資料はこのレポートに限定しています。

## English

**When does a second Thunderbolt 5 cable help?** This independent study examines RDMA between Macs, the MLX and JACCL implementations, and distributed GPT-OSS 120B inference.

The report combines source analysis, CPU experiments, simulated transfers and timing estimates. **Measurements on physical Mac clusters are still needed.** The table above models communication alone for 72 reductions on eight nodes at 2,048 positions and 8 GB/s per link. The predicted gain from a second ring depends on the host bandwidth limit. Can four ports sustain the assumed throughput?

[Join the discussion](https://github.com/shopend/mac-rdma-research/issues/1) with a part number and one question, correction or experiment. No Mac is required to check references or repeat a calculation. Hardware observations, including unsuccessful tests, are welcome.

Parts 01–32 are technical summaries, with revisions of 26 and 28 merged. PDF bookmarks lead to 18 detailed reports. This repository publishes the report only.

---

MacMeshは独立した技術研究です。AppleやMLX開発者との提携関係はありません。  
MacMesh is independent of Apple and the MLX maintainers.
