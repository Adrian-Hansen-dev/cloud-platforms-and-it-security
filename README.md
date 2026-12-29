## Stages der Agent-Pipeline:
1. Baseline (JDK 8 + Maven): Repo klonen, kompilieren und testen; fehlerhafte oder flaky Repos ausschließen
2. Agent-Loop Compile-Fehler (OpenCode, JDK 21): migriert direkt vom Java-8-Stand, bis mvn clean test-compile läuft
3. Agent-Loop Test-Fehler (OpenCode): behebt fehlschlagende Tests, Testdateien bleiben unverändert
4. Migriertes Java-21-Projekt kompilieren und testen
-> Metrik-Erfassung: Build- und Testergebnis, Tokens, Iterationen

## Security Considerations
- Untrusted-Code-Ausführung
    - Container-Isolation
    - Non-Root
    - Ressource-Limits
    - Netzwerk-Egress-Einschränkung
- Schutz vor Prompt Injection & (Reward Hacking)
- Secret-Management
- IAM Least Privilege
- Budget/Token-Limits