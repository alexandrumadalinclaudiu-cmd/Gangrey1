# Avizier GANGREY

Aplicatie de avize pentru Android, cu fisierul avizier.html al tau inauntru
(firme, soferi, tichet cu stampila, trimitere PDF).

## Cum obtii APK-ul

1. Pe pagina repository-ului apasa **Add file → Upload files**.
2. Dezarhiveaza arhiva si trage in pagina TOT ce e in ea:
   `app`, `.github`, `gradle`, `build.gradle`, `settings.gradle`,
   `gradle.properties`, `README.md`. Apoi **Commit changes**.
3. Mergi la tab-ul **Actions**. Construirea porneste singura si tine 3-5 minute.
4. Cand apare bifa verde, deschide rularea si descarca **AvizierGang-APK**.
5. Dezarhiveaza, pune `app-debug.apk` pe telefon, deschide-l si alege **Permite**.

## Daca la Actions nu apare nimic

Inseamna ca folderul `.github` nu s-a urcat. Creeaza-l manual:
**Add file → Create new file**, nume `.github/workflows/build.yml`,
lipeste textul din acest fisier de workflow si apasa Commit.
