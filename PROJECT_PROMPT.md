**# README.md**

**@"**

**# TFG: TPV Hostelería**



**MVP: TPV Windows táctil + comanderos Android + impresión ESC/POS + sync.**

**"@ | Set-Content -Encoding UTF8 README.md**



**# PROJECT\_PROMPT.md (luego podrás ampliar el contenido)**

**@"**

**# PROJECT\_PROMPT.md — ver instrucciones de uso en el README**



**(Pega aquí el prompt de proyecto completo cuando quieras)**

**"@ | Set-Content -Encoding UTF8 PROJECT\_PROMPT.md**



**# .gitignore**

**@'**

**# IDE**

**.idea/**

**\*.iml**

**.vscode/**



**# Java/Gradle**

**.gradle/**

**build/**

**out/**

**\*.log**



**# Android**

**local.properties**

**.cxx/**

**captures/**

**\*.keystore**

**\*.jks**



**# SO**

**.DS\_Store**

**Thumbs.db**

**'@ | Set-Content -Encoding UTF8 .gitignore**



**# CI básico: .github/workflows/build.yml**

**@"**

**name: build**

**on: \[push, pull\_request]**

**jobs:**

  **gradle:**

    **runs-on: ubuntu-latest**

    **steps:**

      **- uses: actions/checkout@v4**

      **- uses: actions/setup-java@v4**

        **with:**

          **distribution: temurin**

          **java-version: '21'**

      **- name: Gradle build (skip if no wrapper yet)**

        **run: |**

          **if \[ -f "gradlew" ]; then ./gradlew build -x test; else echo "No Gradle wrapper yet"; fi**

**"@ | Set-Content -Encoding UTF8 .github\\workflows\\build.yml**



