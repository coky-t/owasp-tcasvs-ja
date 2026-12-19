# TCASVS を使用するには

## シッククライアントアプリケーションセキュリティ検証レベル

The TCASVS defines three priority-based security verification levels, with each level increasing in depth and rigour. Following the OWASP ASVS 5.0 philosophy, levels are allocated primarily by balancing **risk reduction against implementation effort**, rather than by dictating which assessment technique must be used or prescribing rigid rules tied solely to data categories. Organizations should start at Level 1 to establish a critical first-layer baseline and progress toward higher levels according to their application's threat exposure, maturity, and user expectations.

### Verification Methodology and the Fallacy of Testability

Earlier verification standards often equated Level 1 with "black-box" external or binary-only testing and reserved source-code and architecture review for Level 2 and above. In practice, ease of black-box testing is a poor proxy for security impact: some of the highest-impact controls (such as threat modeling, build integrity, or safe library loading) cannot be reliably verified through black-box binary inspection alone, while pure black-box testing without documentation or source access is slower and misses systemic weaknesses.

TCASVS levels therefore define **which security controls are prioritized**, not how limited the assessor's visibility should be. Across all three levels, organizations and verifiers are strongly encouraged to use **hybrid verification**—combining architecture and documentation review, source-code and build-configuration inspection, automated tooling, and dynamic/binary testing—to achieve accurate, repeatable assurance.

### TCASVS Level 1 — First-Layer Baseline

Level 1 represents the critical starting point and minimum first-layer defense that all thick client applications should achieve, keeping the barrier to entry practical while addressing high-likelihood endpoint risks that require few preconditions to exploit: hardcoded credentials, missing TLS or certificate validation, disabled binary exploit mitigations (ASLR, DEP), unsafe DLL/library loading, unsigned auto-updates, and injection or unsafe file/IPC input handling.

Level 1 is not restricted to controls verifiable via black-box binary testing; verifying Level 1 effectively may draw on architecture documentation, build configurations, source code, and runtime testing.

### TCASVS Level 2 — Standard

Level 2 is the target that most thick client applications should strive to achieve. It builds on Level 1 to address broader, more complex, or multi-step thick-client attack scenarios, including structured threat modeling with data flow diagrams, source and build-pipeline secret hygiene, privilege separation and sandboxing, certificate pinning, authenticated IPC, non-pageable memory protection, SAST and fuzzing in the development lifecycle, and secure key derivation and nonce management.

### TCASVS Level 3 — Advanced

Level 3 is intended for applications requiring the highest level of security assurance—particularly those operating in hostile local environments where the endpoint OS, co-resident processes, or local user cannot be trusted, or where targeted attacks by skilled adversaries carry severe impact (such as critical infrastructure control, high-value financial trading, regulated high-assurance workloads, anti-cheat, or DRM).

Level 3 adds defense-in-depth and high-effort controls including hardware-backed key isolation (TPM, Secure Enclave, HSM), hardware-assisted exploit mitigations (CET, PAC/BTI), runtime integrity self-checks and anti-debugging, coverage-guided fuzzing, and cryptographic inventory management.

### Selecting a Target Level

Rather than applying a rigid formula, organizations should evaluate their threat model, adversary capabilities, operational environment, and engineering maturity to choose the target level appropriate for their product—and may selectively pull individual higher-level controls (for example, hardware-backed key storage or IPC integrity) into an L1 or L2 roadmap wherever specific product risks warrant them.

## 本標準を適用するには

### 開発者向け

開発時のセキュリティ受け入れ基準として TCASVS 要件を使用します。

1. アプリケーションのリスクプロファイルに基づき、ターゲットレベルを特定します。
2. 設計および実装時に、関連する章の要件をレビューします。
3. 検証可能なセキュリティコントロールとして要件を実装します。
4. 各要件が満たされていることを検証するテストケースを記述します。

### セキュリティテスト担当者向け

テストフレームワークとして TCASVS を使用します。

1. 評価を適切なレベルにスコープ付けします。
2. 章の要件をテストケースとして使用します。
3. 特定の要件 ID に対する検出結果を文書化します。
4. ギャップをターゲットレベルからの逸脱として報告します。

### 組織向け

ガバナンスツールとして TCASVS を使用します。

1. セキュリティポリシーにターゲットレベルを定義します。
2. ベンダー評価や調達に TCASVS 準拠を含めます。
3. 成熟度指標として準拠を経時的に追跡します。
4. 現状とターゲットレベルの間のギャップを使用して、セキュリティ投資を優先付けします。

## スコープ

TCASVS は、ユーザーが制御するエンドポイント上でローカルに実行するソフトウェアである、シッククライアントアプリケーションに特有のセキュリティ要件をカバーします。これは以下を含みます。

- デスクトップアプリケーション (Windows, macOS, Linux)
- ローカルインストールでのネイティブアプリケーション
- クライアントがブラウザの外部で動作するクライアントサーバーアプリケーション
- Electron, Qt, WPF, WinForms, Swing, および類似のフレームワークのアプリケーション
- ゲームおよびマルチメディアアプリケーション
- エンタープライズツールおよび生産性向上ソフトウェア

TCASVS は以下をカバー **していません**。

- サーバーサイド API セキュリティ ([OWASP ASVS](https://github.com/OWASP/ASVS) を使用する)
- モバイルアプリケーション ([OWASP MASVS](https://github.com/OWASP/owasp-masvs) を使用する)
- ブラウザ内で動作するウェブアプリケーション (OWASP ASVS を使用する)
- IoT ファームウェア (専門的な標準を適用する)

シッククライアントがバックエンドサービスと通信する場合、TCASVS はその通信のクライアントサイドの実装をカバーします。サーバーサイドセキュリティは ASVS を使用して別途検証する必要があります。
