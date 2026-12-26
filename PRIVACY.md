# Privacy Policy — ZentyTelcoPQC
ZentyTelcoPQC operates local-first (`air_gapped=True` by default). All subscriber identifiers, IMSI/SUPI references, and operator hostnames are pseudonymized using one-way SHA-256 alias hashing (`zenty_global.rfc17_contracts.alias_hash_identifier`) before leaving the node. No raw private keys or credentials are transmitted.
