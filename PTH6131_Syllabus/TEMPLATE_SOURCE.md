# Template source

Working snapshot copied 2026-12-15 from the separate `syllabus-template` workspace.
It is the unreleased PTH6111 baseline, not a generic template release. The source
template, class, license, and all baseline images are retained locally. `syllabus.tex`
is the independently customized draft; no runtime reference or symlink to the
upstream workspace is required.

SHA-256 of copied baseline files:

- `inzane_syllabus.cls`: `606ce64569ddf9f4717985e1c924640f3cce060363ee658e04c54af9fdc5cb3f`
- `template.tex`: `4be286a42f45dd87b389f042c027660e0d814861b4573fa88d2daa4709643b76`
- `LICENSE`: `f3e195a9998da690a57a0a1cc09f8354e309f177bb6ddc8f158ae0981f8a31cb`
- `Course_Graphic.png`: `4177af56bb45540ce375d1bbf690aa09ffc6ee1e96c576df23d0c77c3434bf0c`
- `PSUSeeFurther_green_tag.png`: `2459426a77bdbab854f0e159a25d1d72bd3607ce1770f64c8ee81aa0d1e10606`
- `Sarcomere_Structure.png`: `e83ce622643cf33aa72d8cbca8d90a69ad6b5748d388892a4a12eb253a8ff03d`

Compile from this directory with `latexmk -pdf -interaction=nonstopmode -halt-on-error syllabus.tex`.
Content sources: December 2026 Exercise Prescription and Nutrition overview and
outcomes; the archived Legacy/Coker syllabus; user-supplied Spring 2027 calendar
and meeting arrangements. The draft is not an approved syllabus.
