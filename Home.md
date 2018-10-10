Welcome to the it2810-webutvikling-h18-prosjekt-3-47 wiki!


## Commits
En god praksis for `commits` ligger her
[Semantic commits](https://seesparkbox.com/foundry/semantic_commit_messages)

Gjør du endringer som er større enn `hot-fix`, så bør du vurdere å skrive lengre commits

```
commit title (Slik som i semantic commit messages. Skrives i presens)

Lengre beskrivelse, bakgrunn og begrunnelse for hva som gjøres og hvorfor dette ble gjort
```

## Branch-navn
Bør prøve å gi navn på følgende måte:
```
<issuetype>-<issuenum>-<branch name>
# E.x
 Issue type
     |
     |issue number
     |    | 
     |    |   Branch namn (Kort og konsist)
    _|_  _|_ _____|___
    feat-10-client-ui
```
**Issue type**

|Prefix   | Bruksområde                                           |
|:-------:|-------------------------------------------------------|
| wip     | Works in progress; stuff I know won't be finished soon|
| feat    | Feature I'm adding or expanding                       |
| bug     | Bug fix or experiment                                 |
| junk    | Throwaway branch created to experiment                |
| doc     | Custom: Brukt for branches relatert til dokumentasjon |
| exp     | Custom: Eksperimentering                              |

Denne måten å gi navn på er inspirert av Git-flow, med noen modifikasjoner