# kql-security-notes

KQL queries for SOC operations using Microsoft Sentinel / Defender XDR.

## 📁 Structure

| フォルダ | ファイル | 内容 |
|---------|---------|------|
| signin-logs/ | failed_signin_summary.kql | サインイン失敗の集計 |
| signin-logs/ | success_after_failure.kql | 失敗後成功の検出 |
| signin-logs/ | impossible_travel_check.kql | 不可能移動の検出 |
| defender/ | device_alerts_summary.kql | デバイスアラート集計 |
| defender/ | suspicious_process_check.kql | 不審プロセスの検出 |
| incident-response/ | initial_triage_checklist.md | 初動対応チェックリスト |

## 📌 Notes
- All queries are based on public Microsoft documentation and sample data
- No real environment data is included

---
🔍 SOC Analyst | Microsoft Sentinel / Defender XDR / KQL
