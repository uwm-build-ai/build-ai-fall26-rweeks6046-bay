# 🐾 Adoption Day
Richard A. Weeks
Play the tour
{: .avatar_trigger target="app_tour" }

```yaml
face:
  skin: "#ecc5a8"
  hair: full
  hair_color: "#7a746e"
  glasses: none
  wear: shirt
script:
- do: read
    say: "Welcome to Adoption Day. Three campuses, and the sky over each one."
- at: campus_grid
    do: select
    with: Racine
    say: "Pick Racine: the map flies south, and the sky is asked again, for Racine."
- at: campus_grid
    do: select
    with: Milwaukee
    say: "And back to Milwaukee. Dry and not too hot: the dogs go out."
- at: menu
    do: open
    with: Author
    say: "I'm Richard A. Weeks. I built this in one semester, and I am a U.S. Marine Corps veteran and first-generation UW-Milwaukee BSIST student finishing with a 3.85 GPA."
- do: read
stories: {}
```
{: .avatar #app_tour size="100" }