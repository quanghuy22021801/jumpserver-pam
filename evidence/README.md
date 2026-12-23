# Evidence handling

Every screenshot used in a module is listed in the index with its source file, the SHA-256 of the original and of the published copy, how it was handled, and what it shows.

- [Evidence index](evidence-index.csv)
- [Published SHA-256 manifest](SHA256SUMS.txt)

Check the published files from the repository root:

```bash
sha256sum -c evidence/SHA256SUMS.txt
```

Screenshots were selected for relevance and cropped or masked where they showed browser chrome or unrelated content. Lab account names and private addresses are kept because they are needed to read the results. Agent keys, `config.txt`, private keys, OTP enrolment codes, passwords, database dumps and raw recordings are not included.
