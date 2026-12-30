Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-stripe
```

Then give `stripe/pricing-table` the table's ID and your publishable key, both in the code Stripe offers for the table. The publishable key is meant to be public. Never use the secret key, which starts with `sk_`:

```go-html-template
{{< stripe/pricing-table id=prctbl_YOUR_TABLE publishable-key=pk_live_YOUR_KEY >}}
```

Layouts have a partial of the same name:

```go-html-template
{{ partial "stripe/pricing-table" (dict "Page" . "ID" "prctbl_YOUR_TABLE" "Key" "pk_live_YOUR_KEY") }}
```

The build fetches Stripe's script and puts a copy on the site, so it needs the network.
