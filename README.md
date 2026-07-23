# nous-price

CLI tool that lists models available on the [Nous Research inference API](https://inference-api.nousresearch.com/v1/models) with their pricing, context size, and creation date.

No dependencies — Python 3.8+ standard library only.

## Install

```bash
curl -o ~/.local/bin/nous-price https://raw.githubusercontent.com/scotty1257/nous-price/main/nous-price
chmod +x ~/.local/bin/nous-price
```

## Usage

```
nous-price                          # table of all models
nous-price --sort input             # sort by input price (also: name, output, context, created)
nous-price --json                   # raw JSON output
nous-price --max-name 40            # truncate long model ids
```

## Example output

```
MODEL                              INPUT /1M  OUTPUT /1M  CONTEXT     CREATED
---------------------------------  ---------  ----------  -------  ----------
anthropic/claude-opus-4.7               $4         $20       1M  2026-04-16
google/gemini-3.6-flash                $1.2          $6    1.05M  2026-07-21
poolside/laguna-s-2.1:free             free         free    1.05M  2026-07-21
```

Prices are shown per million tokens (the API returns per-token prices, which this tool multiplies by 1,000,000). Free models display `free`. Context sizes are formatted as K/M token counts. Creation dates are UTC (`YYYY-MM-DD`).
