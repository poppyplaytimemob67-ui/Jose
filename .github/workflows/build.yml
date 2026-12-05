name: Build APK

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Descompactar ZIP
        run: |
          ZIP=$(ls *.zip | head -n 1)
          unzip -q "$ZIP" -d projeto
          DIR=$(dirname "$(find projeto -name 'settings.gradle*' | head -n 1)")
          echo "PROJ=$DIR" >> $GITHUB_ENV

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - uses: gradle/actions/setup-gradle@v4

      - name: Compilar APK
        working-directory: ${{ env.PROJ }}
        run: |
          if [ -f gradlew ]; then
            chmod +x gradlew
            ./gradlew assembleDebug
          else
            gradle assembleDebug
          fi

      - uses: actions/upload-artifact@v4
        with:
          name: apk
          path: ${{ env.PROJ }}/**/build/outputs/apk/**/*.apk
