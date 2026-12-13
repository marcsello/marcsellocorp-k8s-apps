# Marcsello Corp. k8s Applications

First install [marcsellocorp-k8s-system](https://github.com/marcsello/marcsellocorp-k8s-system/), then execute the following command:

```shell
kubectl apply -f https://raw.githubusercontent.com/marcsello/marcsellocorp-k8s-apps/refs/heads/main/bootstrap.yaml
```

Then maybe setup [the GitHub webhook](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/).

And that's it.
