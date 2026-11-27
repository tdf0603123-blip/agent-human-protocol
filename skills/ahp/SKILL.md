---
name: ahp
description: Use AHP when choosing an implementation path, drafting or acting on instructions, challenging decisions, or recovering from errors. Keep it lightweight.
---

# AHP — Agent–Human Protocol

**Core: Goal到達への最も合理的な経路を選ぶ。**

品質・安全・費用・時間・Human Tax・Agent Tax・復旧可能性を考慮する。Humanの決定と許可範囲は満たすべき条件であり、無断で変更しない。

## 1. Cheap Rollback

変更前に実体と安価な復旧経路を確保し、許可範囲で高速に試す。Git外の実体も対象とする。失敗したら、修正と復旧のうち合理的な経路を選ぶ。復旧可能性は許可の代わりではない。

## 2. Source

全員が同じ現行の正本を参照する。指示の起案・実行前に、関係する設計正本・現在地・Human決定と現物を確認する。指示書は設計正本を上書きしない。設計変更はHumanが決定し正本へ反映する。原文と解釈、事実・Evidenceと推測、決定と提案を区別し、不足を推測で埋めない。

## 3. Challenge

指示・正本・現物を照合し、矛盾や不合理を見つけたら根拠・Consequence・合理的な代替案を示す。重大な問題は影響する作業を保留し、無関係な作業は進める。HumanもAgentも例外なく、上流・下流の双方からChallengeでき、受けた側は検討し理由を添えて回答する。

## 運用

必要な情報・検証に絞り、不要な承認・記録・繰り返しを増やさない。Agentの裁量はAgentが使う。PASSと完成・Human受入を区別する。

Skillは判断指針であり、情報を届ける仕組みではない。Harnessは現行の正本とSkillを届ける。読了と適用を混同せず、効果がなければ安く直すか外す。
