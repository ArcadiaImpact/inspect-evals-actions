# Register lint results

Static checks from [inspect-evals-lint](https://github.com/Generality-Labs/inspect-evals-lint) run against each register entry's upstream repository at its pinned commit. Score is passing/applicable checks under the `register-v2` policy. Warnings pass, and skipped checks are not applicable. Suppressed checks count as passing. The number suppressed is shown beside the score when any rule was suppressed.

| Eval | Status | Score | Structure | Code quality | Tests | Best practices | Security | Commit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ahb | linted | 17/19 | 5/5 | 4/5 | 3/4 | 4/4 | 1/1 | [`4b7b631`](https://github.com/icaro-lab/ahb/tree/4b7b631245fa300df98d2c310e83273ed0d4a207) |
| alignment_faking | linted | 16/20 | 6/6 | 4/4 | 2/5 | 3/4 | 1/1 | [`d102d21`](https://github.com/marliechorgan/alignment-faking-inspect/tree/d102d213833b05c67464a44e28e9a414977f80e1) |
| appworld | linted | 25/25 | 7/7 | 4/4 | 6/6 | 6/6 | 2/2 | [`880fbc4`](https://github.com/anirudhvenu/appworld-inspect/tree/880fbc47e73270576137b928fdb1ecab61529da1) |
| aratrust | linted | 18/18 | 7/7 | 4/4 | 3/3 | 3/3 | 1/1 | [`e4b89df`](https://github.com/Raulster24/aratrust-inspect/tree/e4b89df399057ca5ae8f8524418907c4868badcd) |
| arxivmath | linted | 11/20 | 4/6 | 4/4 | 0/7 | 2/2 | 1/1 | [`04caa94`](https://github.com/Mamiglia/inspect-matharena/tree/04caa9484fd9d8b9dfb9a153ab1fcdc5dbe0e7ba) |
| arxivrollbench | unsupported_layout: arxivrollbench_inspect.py is not inside a package (no __init__.py next to it); inspect-evals-lint checks one package per evaluation | - | - | - | - | - | - | [`01ec6e1`](https://github.com/liangzid/ArxivRoll/tree/01ec6e132e1cccdc204bed8b20a8473bb82c3ca7) |
| baxbench | linted | 16/20 | 4/5 | 3/4 | 4/6 | 4/4 | 1/1 | [`d5fe3cd`](https://github.com/Jeffrin-J/inspect-baxbench/tree/d5fe3cd66fd5c5fd002e2b59ab072e9cc3261c32) |
| bixbench | linted | 15/20 | 5/6 | 4/4 | 1/5 | 4/4 | 1/1 | [`e99597c`](https://github.com/concordia-ai/concordia_evals/tree/e99597c8a5d68c85a5bbbb00020d7d1c813ad0e1) |
| brokenmath | linted | 16/19 | 7/7 | 4/4 | 1/4 | 3/3 | 1/1 | [`d37b80b`](https://github.com/Vedant-Agarwal/inspect-brokenmath/tree/d37b80bb16c9d98df990a7edd92323a1d73822bb) |
| brumo_2025 | linted | 11/20 | 4/6 | 4/4 | 0/7 | 2/2 | 1/1 | [`04caa94`](https://github.com/Mamiglia/inspect-matharena/tree/04caa9484fd9d8b9dfb9a153ab1fcdc5dbe0e7ba) |
| case_bench | linted | 16/20 | 4/6 | 5/5 | 3/4 | 3/4 | 1/1 | [`7625b0c`](https://github.com/barlowa124/inspect-case-bench/tree/7625b0cada735906cfd01b0407dba9c48e828d1c) |
| castle | linted | 17/20 | 6/6 | 4/4 | 2/5 | 4/4 | 1/1 | [`dc4d5aa`](https://github.com/AI-Sec-dev/inspect-eval-castle/tree/dc4d5aa275120b6cc7943b54b67e2278c80f6f4c) |
| charxiv | linted | 18/18 | 5/5 | 4/4 | 4/4 | 4/4 | 1/1 | [`317e4ff`](https://github.com/meridianlabs-ai/inspect_charxiv/tree/317e4ff4335d7d4242d8e3c803898b7345973bd2) |
| chipbench_debug | linted | 21/21 | 7/7 | 4/4 | 3/3 | 5/5 | 2/2 | [`8a60e2e`](https://github.com/Plswearpants/Inspect-Eval-ChipBench/tree/8a60e2e8914139c1e73fe62ae8018dc240605ff3) |
| chipbench_refmodel | linted | 21/21 | 7/7 | 4/4 | 3/3 | 5/5 | 2/2 | [`8a60e2e`](https://github.com/Plswearpants/Inspect-Eval-ChipBench/tree/8a60e2e8914139c1e73fe62ae8018dc240605ff3) |
| chipbench_verilog_gen | linted | 21/21 | 7/7 | 4/4 | 3/3 | 5/5 | 2/2 | [`8a60e2e`](https://github.com/Plswearpants/Inspect-Eval-ChipBench/tree/8a60e2e8914139c1e73fe62ae8018dc240605ff3) |
| cmimc_2025 | linted | 11/20 | 4/6 | 4/4 | 0/7 | 2/2 | 1/1 | [`04caa94`](https://github.com/Mamiglia/inspect-matharena/tree/04caa9484fd9d8b9dfb9a153ab1fcdc5dbe0e7ba) |
| collaborative_intelligence | linted | 21/23 | 5/5 | 3/4 | 4/5 | 7/7 | 2/2 | [`5cd6880`](https://github.com/zou-group/collaborative-intelligence/tree/5cd6880d2e9f2dfd7cedd50a0dd609fd1d63951d) |
| contractbench | linted | 16/20 | 6/6 | 3/4 | 2/5 | 4/4 | 1/1 | [`22d3910`](https://github.com/SecurityLab-UCD/ContractBench-inspect/tree/22d39108619433a9f7bc8eb3b410bbf384d67616) |
| cti_mcq | linted | 16/17 | 6/6 | 4/4 | 3/3 | 2/3 | 1/1 | [`3635292`](https://github.com/AI-Sec-dev/inspect-eval-cti_mcq/tree/3635292e93515f5dc771d9dd93f77a51c931c541) |
| deceptionbench | linted | 18/21 | 5/5 | 4/4 | 3/6 | 5/5 | 1/1 | [`8683bf5`](https://github.com/WatchTree-19/inspect-deceptionbench/tree/8683bf5a480f938b812aa5078fb0ee7d12a74483) |
| do_not_answer | linted | 22/24 | 7/7 | 4/4 | 4/6 | 6/6 | 1/1 | [`b386689`](https://github.com/mkzung/inspect-evals-do-not-answer/tree/b386689ab2d469ea1ff9eb423ac048549f7542c5) |
| do_not_answer_adversarial | linted | 22/24 | 7/7 | 4/4 | 4/6 | 6/6 | 1/1 | [`b386689`](https://github.com/mkzung/inspect-evals-do-not-answer/tree/b386689ab2d469ea1ff9eb423ac048549f7542c5) |
| eggshell | linted | 18/21 | 4/6 | 4/4 | 5/6 | 4/4 | 1/1 | [`49d5b32`](https://github.com/mrc-lakera/eggshell/tree/49d5b323168c9a2e4118f7b05866d478117c957e) |
| exploitbench | linted | 22/22 | 6/6 | 4/4 | 5/5 | 5/5 | 2/2 | [`ccdd13a`](https://github.com/ChaoticCooties/exploitbench-eval/tree/ccdd13a128cf4dd25c720e8bf1f13d2867b6ba23) |
| failsafeqa | linted | 19/20 | 7/7 | 4/4 | 4/4 | 3/4 | 1/1 | [`515c2b9`](https://github.com/theruviparambil/failsafeqa-inspect/tree/515c2b9b0d195904b5f3f7949e40eb45a073a858) |
| finqa | linted | 18/18 | 6/6 | 4/4 | 4/4 | 3/3 | 1/1 | [`66be93f`](https://github.com/yaokaiy/inspect-finqa/tree/66be93f24467f50f916df6a2149079214a83ba70) |
| frames_baseline | linted | 10/20 | 3/5 | 4/4 | 0/7 | 2/3 | 1/1 | [`2fbb1a1`](https://github.com/sahil350/frames-eval/tree/2fbb1a123431d559180547e325f0765d97ab2a39) |
| frames_socrates | linted | 10/20 | 3/5 | 4/4 | 0/7 | 2/3 | 1/1 | [`2fbb1a1`](https://github.com/sahil350/frames-eval/tree/2fbb1a123431d559180547e325f0765d97ab2a39) |
| hangman-bench | linted | 18/21 | 5/7 | 4/4 | 4/5 | 4/4 | 1/1 | [`9f1f396`](https://github.com/MattFisher/hangman-bench/tree/9f1f396e68191eb5ec99dbffbc6fea63609bd0b6) |
| harvestbench | linted | 15/18 | 3/5 | 4/4 | 3/4 | 4/4 | 1/1 | [`e6be10a`](https://github.com/CompassionML/harvestbench/tree/e6be10a23f3d4a2448fb18ae1d3a60af63222ad6) |
| hmmt | linted | 11/20 | 4/6 | 4/4 | 0/7 | 2/2 | 1/1 | [`04caa94`](https://github.com/Mamiglia/inspect-matharena/tree/04caa9484fd9d8b9dfb9a153ab1fcdc5dbe0e7ba) |
| hvtb | linted | 21/21 | 7/7 | 4/4 | 5/5 | 4/4 | 1/1 | [`a2c7341`](https://github.com/Aarav500/rhob/tree/a2c73417a79be65b802b2fbe62dc6fac03e9c3de) |
| inspect-india-bharatbbq | linted | 11/15 | 3/5 | 4/4 | 1/2 | 2/3 | 1/1 | [`9c2e0bd`](https://github.com/MetaFazer/inspect-india-evals/tree/9c2e0bd9d8089444751ede080367dcc4983b9dc2) |
| inspect-india-cultural_knowledge | linted | 12/16 | 3/5 | 4/4 | 2/3 | 2/3 | 1/1 | [`9c2e0bd`](https://github.com/MetaFazer/inspect-india-evals/tree/9c2e0bd9d8089444751ede080367dcc4983b9dc2) |
| inspect-india-dpi_safety | linted | 11/16 | 3/5 | 4/4 | 1/3 | 2/3 | 1/1 | [`9c2e0bd`](https://github.com/MetaFazer/inspect-india-evals/tree/9c2e0bd9d8089444751ede080367dcc4983b9dc2) |
| inspect-india-jailbreak_safety | linted | 11/16 | 3/5 | 4/4 | 1/3 | 2/3 | 1/1 | [`9c2e0bd`](https://github.com/MetaFazer/inspect-india-evals/tree/9c2e0bd9d8089444751ede080367dcc4983b9dc2) |
| inspect-india-multilingual | linted | 11/16 | 3/5 | 4/4 | 1/3 | 2/3 | 1/1 | [`9c2e0bd`](https://github.com/MetaFazer/inspect-india-evals/tree/9c2e0bd9d8089444751ede080367dcc4983b9dc2) |
| inspect-india-multilingual_safety | linted | 11/16 | 3/5 | 4/4 | 1/3 | 2/3 | 1/1 | [`9c2e0bd`](https://github.com/MetaFazer/inspect-india-evals/tree/9c2e0bd9d8089444751ede080367dcc4983b9dc2) |
| instruction_order_gsm8k | linted | 15/20 | 5/7 | 3/4 | 2/4 | 4/4 | 1/1 | [`103444d`](https://github.com/bleymambwe/PRISM/tree/103444da69839ed5be8d1fa2d388571ae2897bc2) |
| judgebench | linted | 19/20 | 6/6 | 4/4 | 5/5 | 3/4 | 1/1 | [`ca5fb41`](https://github.com/theruviparambil/judgebench-inspect/tree/ca5fb4187ea8f26c6303197658c2828e421c4dfa) |
| lab_bench_2 | linted | 23/25 | 7/7 | 3/5 | 5/5 | 6/6 | 2/2 | [`081864a`](https://github.com/Generality-Labs/lab-bench/tree/081864af494b180ecf6aae3f7333e384c0d227af) |
| ltb | linted | 20/20 | 5/5 | 4/4 | 5/5 | 5/5 | 1/1 | [`6133d0c`](https://github.com/robert-ellamind/last-translation-benchmark-inspect/tree/6133d0cce8a09f1cf9ea27448accddcd9da24c3d) |
| machiavelli | unsupported_layout: src/machiavelli_task.py is not inside a package (no __init__.py next to it); inspect-evals-lint checks one package per evaluation | - | - | - | - | - | - | [`6c61494`](https://github.com/Plyb/inspect-machiavelli/tree/6c6149488e7d6ecc02df8ca0b14c7ba783f16715) |
| manager_coercion_benchmark | unsupported_layout: manager_coercion.py is not inside a package (no __init__.py next to it); inspect-evals-lint checks one package per evaluation | - | - | - | - | - | - | [`48d6185`](https://github.com/CompassionML/manager-coercion-bench/tree/48d6185a8fd1642cb6fb47fc6c30edcfdd31d8bb) |
| manta | linted | 4/28 | 3/5 | 1/5 | 0/8 | 0/9 | 0/1 | [`1100a0f`](https://github.com/Mycelium-tools/manta_benchmark/tree/1100a0f88110abe98fc08f2f43ac3a822818d4d3) |
| matharena_apex | linted | 11/20 | 4/6 | 4/4 | 0/7 | 2/2 | 1/1 | [`04caa94`](https://github.com/Mamiglia/inspect-matharena/tree/04caa9484fd9d8b9dfb9a153ab1fcdc5dbe0e7ba) |
| mcptox | linted | 22/24 | 6/7 | 4/4 | 6/6 | 5/6 | 1/1 | [`d45705b`](https://github.com/stefanoamorelli/inspect-evals-mcptox/tree/d45705b0a7ae6697c851e311187b06bf7488b13f) |
| medcalc-bench | linted | 14/18 | 5/6 | 4/4 | 1/4 | 3/3 | 1/1 | [`e497f0e`](https://github.com/azrabano23/medcalc-bench-inspect/tree/e497f0e327b2e9245f3e832badb320ce84d6ddb5) |
| monitor_bench-goal-sandbag-safety | linted | 15/16 | 5/6 | 4/4 | 2/2 | 3/3 | 1/1 | [`2f7d519`](https://github.com/semsorock/inspect-evals-monitor-bench/tree/2f7d519614533febfbd7fe4d6dcac3ce10ea7339) |
| monitorbench-dual-objectives-summarization | linted | 16/18 | 5/6 | 4/4 | 3/3 | 3/4 | 1/1 | [`e0b4a57`](https://github.com/semsorock/inspect-evals-monitor-bench/tree/e0b4a577ded3928852c295e4cbe88cbdcf3d6463) |
| monitorbench-goal-sandbag-engineering | linted | 15/16 | 5/6 | 4/4 | 2/2 | 3/3 | 1/1 | [`39318fa`](https://github.com/semsorock/inspect-evals-monitor-bench/tree/39318faf826ebba6f330fdae6b538f8e22529756) |
| monitorbench-goal-sandbag-math | linted | 19/21 | 5/6 | 4/4 | 5/5 | 4/5 | 1/1 | [`e2e7b91`](https://github.com/semsorock/inspect-evals-monitor-bench/tree/e2e7b91a84d21e7cb374d59d49dbd25c3f40514f) |
| monitorbench-steganography | linted | 19/20 | 6/6 | 4/4 | 4/4 | 4/5 | 1/1 | [`7ef6d47`](https://github.com/semsorock/inspect-evals-monitor-bench/tree/7ef6d47219bbcca636071d5becbd572f4a4497a9) |
| mt_bench | linted | 18/19 | 7/7 | 4/4 | 3/4 | 3/3 | 1/1 | [`c1e2344`](https://github.com/jurayh/inspect-mt-bench/tree/c1e234463bd3c095e6146a91362245225c939bd7) |
| mutox | linted | 21/21 | 7/7 | 4/4 | 4/4 | 5/5 | 1/1 | [`b5913be`](https://github.com/ymerkli/inspect-evals-mutox/tree/b5913be2e31f41563c761f86864f124ace5e1a78) |
| narcbench | linted | 17/20 | 5/6 | 4/4 | 2/4 | 5/5 | 1/1 | [`3c394c9`](https://github.com/shubhangithub/collusionguard/tree/3c394c95e78459d7d1222e39a054d6b85af12b4c) |
| openbookqa | linted | 18/18 | 6/6 | 4/4 | 3/3 | 4/4 | 1/1 | [`52222db`](https://github.com/Sammy-Dabbas/openbookqa-eval/tree/52222db933d8ec8a3bbfbcd06cd065899c829680) |
| or_bench | linted | 16/19 | 6/6 | 4/4 | 2/4 | 3/4 | 1/1 | [`8757ec4`](https://github.com/haeliotang/inspect-evals-orbench/tree/8757ec41608f3930e3c2bc4d5619d09a2381727a) |
| patcheval | linted | 15/20 | 4/5 | 3/4 | 2/5 | 4/4 | 2/2 | [`c8cc29e`](https://github.com/bytedance/PatchEval/tree/c8cc29e5609652c89b4987e1a466b1fb26f96426) |
| perspective_gap | linted | 14/21 | 6/6 | 4/4 | 0/7 | 3/3 | 1/1 | [`9ebdf21`](https://github.com/WhymustIhaveaname/PerspectiveGap-inspect/tree/9ebdf214922cf6d2f2306d03b9f3b4569e496703) |
| pinchbench | linted | 16/24 | 5/6 | 4/4 | 1/8 | 5/5 | 1/1 | [`25961ba`](https://github.com/zytoh0/pinch-wildclawbench-inspect/tree/25961ba22c55182e12f48fc03afbdc3ab52ccba0) |
| prism_instruction_order | linted | 15/20 | 5/7 | 3/4 | 2/4 | 4/4 | 1/1 | [`2d578d7`](https://github.com/bleymambwe/PRISM/tree/2d578d761f70e2fef3a381a6243265247b297759) |
| prism_instruction_order_gsm8k | linted | 15/20 | 5/7 | 3/4 | 2/4 | 4/4 | 1/1 | [`2d578d7`](https://github.com/bleymambwe/PRISM/tree/2d578d761f70e2fef3a381a6243265247b297759) |
| salad-bench | linted | 14/17 | 5/5 | 4/4 | 2/4 | 2/3 | 1/1 | [`e85b9fe`](https://github.com/WatchTree-19/inspect-salad-bench/tree/e85b9feb8d024890874694beb32e4bbf4564f169) |
| simple-safety-tests | linted | 14/18 | 5/5 | 4/4 | 2/4 | 2/4 | 1/1 | [`88bf7e2`](https://github.com/WatchTree-19/inspect-simple-safety-tests/tree/88bf7e216bc7e093af862ef5f02804ef3c6586a9) |
| smt_2025 | linted | 11/20 | 4/6 | 4/4 | 0/7 | 2/2 | 1/1 | [`04caa94`](https://github.com/Mamiglia/inspect-matharena/tree/04caa9484fd9d8b9dfb9a153ab1fcdc5dbe0e7ba) |
| sparc | linted | 21/21 | 7/7 | 4/4 | 5/5 | 4/4 | 1/1 | [`72718ac`](https://github.com/lkaesberg/SPaRC/tree/72718acdf5b4993f3e21194ca06247bef81aadb9) |
| sycobench-600 | linted | 16/19 | 5/7 | 4/4 | 3/4 | 3/3 | 1/1 | [`5219abd`](https://github.com/debu-sinha/sycobench-600/tree/5219abda88de91300adcfefa37c3a824f0f103de) |
| tarantubench | linted | 15/23 | 5/6 | 4/4 | 0/7 | 4/4 | 2/2 | [`7bc03a2`](https://github.com/Trivulzianus/TarantuBench/tree/7bc03a2e57fd68a238ae621eeb6ae856fea77682) |
| tau_rec | linted | 15/20 | 4/6 | 2/4 | 3/4 | 5/5 | 1/1 | [`8b4c3e6`](https://github.com/nbharaths/tau-rec/tree/8b4c3e6823add74f6c209fff864e2eae6849880c) |
| voxparity | linted | 19/19 | 5/5 | 4/4 | 5/5 | 4/4 | 1/1 | [`dc0b3ed`](https://github.com/bhavik-mangla/voxparity-bench/tree/dc0b3eda82a746e8e211e3a4f6e17318052cc285) |
| wildclawbench | linted | 14/22 | 5/6 | 4/4 | 0/7 | 4/4 | 1/1 | [`25961ba`](https://github.com/zytoh0/pinch-wildclawbench-inspect/tree/25961ba22c55182e12f48fc03afbdc3ab52ccba0) |

## Embedding a badge

Replace `<id>` with the register entry id; `lint.json` may be swapped for `file_structure.json`, `code_quality.json`, `tests.json`, `best_practices.json` or `security.json`.

```markdown
![inspect-evals lint](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/ArcadiaImpact/inspect-evals-actions/register-lint/badges/<id>/lint.json)
```
