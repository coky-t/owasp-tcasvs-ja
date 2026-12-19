# V2 構築、展開、環境の堅牢化 (Build, Deployment, and Environment Hardening)

## 管理目標

シッククライアントアプリケーションは、不要な攻撃対象領域を排除し、利用可能なプラットフォームセキュリティ機能を活用するような形で構築、パッケージ化、デプロイ、構成されるようにします。この章では、サプライチェーンの完全性、コンパイラレベルのエクスプロイト緩和、安全なインストールおよびアップデートのメカニズム、実行時権限の最小化をカバーします。

## V2.1 ビルドとサプライチェーンのセキュリティ (Build and Supply Chain Security)

このセクションはビルドパイプラインとサードパーティ依存関係の完全性を取り扱い、製品アーティファクトが信頼でき、最小限であり、追跡可能であることを確保します。

| # | 説明 | レベル | ソース |
|---|------|:------:|--------|
| V2.1.1 | アプリケーションのビルドおよびデプロイメントのプロセスが、完全性保護されたビルド環境を備えた CI/CD パイプラインを使用して自動化されており、再現可能なアーティファクトを生成することを検証します。 | 2 | TASVS |
| V2.1.2 | アプリケーションおよびすべての依存関係が、自動化されたスクリプトから再デプロイできること、あるいは文書化された復旧時間枠内にバックアップから復元できることを検証します。 | 2 | TASVS |
| V2.1.3 | 製品ビルドが、すべての不要な機能、サンプルコード、ドキュメント、テストユーティリティ、開発設定を除外していることを検証します。 | 1 | TASVS |
| V2.1.4 | すべてのサードパーティコンポーネントが、事前定義され、信頼でき、継続的に保守されているリポジトリから取得されており、ダウンロードされたアーティファクトの完全性検証していることを検証します。 | 1 | TASVS |
| V2.1.5 | ソフトウェア部品表 (SBOM) が、推移的依存関係を含む、使用しているすべてのサードパーティライブラリについて維持されており、リリースごとに更新されていることを検証します。 | 2 | TASVS |
| V2.1.6 | 製品ビルドが、デバッグシンボル、詳細なエラー文字列、開発者クレデンシャルの埋め込みを含まないこと検証します。 | 1 | New |
| V2.1.7 | リリースされるバイナリおよびインストーラが適切で有効期間内にある証明書を用いてコード署名されていること、および、署名鍵がハードウェア (HSM または同等のもの) によって保護されていることを検証します。 | 2 | New |
| V2.1.8 | ビルドシステムが、依存関係を完全性ハッシュでピン留めし、内部パッケージに対してプライベートレジストリを優先的に使用することで、依存関係混乱攻撃から保護されていることを検証します。 | 2 | New |
| V2.1.9 | Verify that application source code and build configurations do not contain hardcoded secrets (such as API keys, connection strings, code-signing or notarization credentials, symbol-server tokens, or package-registry credentials), and that build-time secrets are injected ephemerally from a dedicated secrets management solution. | 2 | New |

## V2.2 環境の堅牢化 (Environment Hardening)

このセクションは、メモリ破損の悪用のコストを高めるために本番ビルドで有効にしなければならない、コンパイラと OS レベルの悪用緩和策をカバーします。

| # | 説明 | レベル | ソース |
|---|------|:------:|--------|
| V2.2.1 | コンパイラやリンカのフラグが、スタックカナリア、スタックのランダム化、データ実行防止など、すべての利用可能なエクスプロイト緩和策を有効にしていること、および、ビルドが、安全でないポインタ、メモリ、書式文字列、整数、文字列の操作で失敗することを検証します。 | 1 | TASVS |
| V2.2.2 | アプリケーションバイナリが、高エントロピーのベースアドレスを備えた位置独立実行形式 (PIE) としてコンパイルされることにより、アドレス空間配置のランダム化 (ASLR) を有効にしていることを検証します。 | 1 | New |
| V2.2.3 | データ実行防止 (DEP/NX) がすべての実行可能モジュールに適用されており、データセグメントからのコード実行を防止していることを検証します。 | 1 | New |
| V2.2.4 | Control Flow Integrity (CFI) が、Windows 上の Control Flow Guard (CFG) や Clang/LLVM 上の Control Flow Integrity (CFI) などの、コンパイラツールチェーンによってサポートされている場合に有効にしていることを検証します。 | 2 | New |
| V2.2.5 | ハードウェア支援のエクスプロイト緩和策 (Intel CET シャドウスタックや ARM PAC/BTI など) が、それらをサポートするプラットフォームを対象とするビルドにおいて、有効にされていることを検証します。 | 3 | New |
| V2.2.6 | アプリケーションが実行時に OS レベルのセキュリティ機能を無効にしたり弱めたりしていないことを検証します (例: SetProcessDEPPolicy を呼び出して DEP を無効にする、メモリを正当性なしで RWX としてマークする)。 | 2 | New |

## V2.3 インストールとアップデートのセキュリティ (Installation and Update Security)

This section ensures that installers and auto-update mechanisms cannot be subverted to deliver tampered code or escalate privileges beyond what is necessary.

| # | 説明 | レベル | ソース |
|---|------|:------:|--------|
| V2.3.1 | Verify that the installer validates its own integrity before execution (e.g., embedded signature verification or checksum validation from a trusted manifest). | 1 | New |
| V2.3.2 | Verify that the installer does not create temporary files with insecure permissions in world-writable directories, or that such files are integrity-checked before use. | 1 | New |
| V2.3.3 | Verify that the application's auto-update mechanism validates cryptographic signatures on update packages before applying them, using a trust anchor independent of the downloaded package. | 1 | New |
| V2.3.4 | Verify that the auto-update mechanism uses TLS with certificate pinning or equivalent for update downloads, and fails closed if verification fails. | 2 | New |
| V2.3.5 | Verify that the installer and application use safe DLL search order and do not load libraries from user-writable or uncontrolled directories, preventing DLL sideloading and search-order hijacking. | 1 | New |
| V2.3.6 | Verify that installer privilege elevation (e.g., UAC prompts on Windows) is limited to the minimum operations that require elevated privileges, and that elevated child processes are not exposed to untrusted input. | 2 | New |

## V2.4 特権とパーミッションの管理 (Privilege and Permission Management)

This section addresses runtime privilege minimization, process isolation, and proper access control on filesystem and IPC objects created by the application.

| # | 説明 | レベル | ソース |
|---|------|:------:|--------|
| V2.4.1 | Verify that the application runs with the minimum privileges required for its functionality, and that elevated components expose only the minimum necessary IPC interface surface. | 1 | TASVS |
| V2.4.2 | Verify that the application satisfies the "Rule of 2": it does not simultaneously process untrustworthy input, use a memory-unsafe language, and run with elevated privileges or without a sandbox. | 1 | TASVS |
| V2.4.3 | Verify that filesystem permissions are correctly restricted on all directories and files created, modified, or accessed during installation and at runtime, preventing unauthorized read, write, or execute access by lower-privileged users. | 1 | TASVS |
| V2.4.4 | Verify that Windows services or system daemons used by the application run under dedicated service accounts with minimal privileges, not as LocalSystem, root, or equivalent unless explicitly justified and documented. | 2 | New |
| V2.4.5 | Verify that configuration files, registry keys, and local databases used by the application are protected with restrictive ACLs preventing modification by non-administrative users. | 1 | New |
| V2.4.6 | Verify that the application implements sandboxing or process isolation for components that handle untrusted input (e.g., file parsers, protocol handlers, plugin hosts), limiting access to the filesystem, network, and system APIs. | 2 | New |
| V2.4.7 | Verify that named pipes, shared memory segments, and other OS IPC objects created by the application use restrictive security descriptors that prevent connection or modification by unauthorized processes. | 2 | New |
| V2.4.8 | Verify that feature flags and client-side configuration toggles are not relied upon to enforce authorization, entitlements, or security controls, that privileged actions and restricted functionality are enforced at a trusted boundary (backend service or privileged local daemon), and that administrator-managed security flags cannot be overridden by unprivileged users via local configuration, environment variables, or command-line arguments. | 1 | New |

## 参考情報

- [OWASP ASVS 5.0.0](https://github.com/OWASP/ASVS)
- [CWE/SANS Top 25](https://cwe.mitre.org/top25/)
- [Microsoft Security Development Lifecycle](https://www.microsoft.com/en-us/securityengineering/sdl)
- [NIST SP 800-218 - Secure Software Development Framework](https://csrc.nist.gov/publications/detail/sp/800-218/final)
- [SLSA Supply Chain Levels for Software Artifacts](https://slsa.dev/)
