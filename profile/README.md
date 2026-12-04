## clont

a long-running, **read-only** agent that watches your cloud for broken things and wasted money.

it sits next to your aws accounts, vmware iron and kubernetes clusters, looks around every few
minutes and pings you on slack / discord / telegram when something is wrong or costs more than it
should. every call is a `describe` / `get` / `list` — it never changes anything.

```sh
pip install clont
clont run --summary report.txt
```

- repo: [clont-app/clont](https://github.com/clont-app/clont)
- pypi: [clont](https://pypi.org/project/clont/)
- image: `ghcr.io/clont-app/clont`
