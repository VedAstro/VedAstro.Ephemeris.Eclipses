# VedAstro Ephemeris · Solar & Lunar Eclipse Circumstances

Find a solar or lunar eclipse and inspect contact times, magnitude, visibility, and the location of maximum eclipse. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Solar-Lunar-Eclipse-Times-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `global-solar` | When and where was the maximum of the next solar eclipse after April 1, 2024? | Read the global event and maximum location. |
| `dallas-solar` | What were the contact times for the same eclipse in Dallas? | Read event and contacts for the observer coordinates. |
| `global-lunar` | When was the next lunar eclipse after August 2024? | Read the type and timing. Available contacts depend on the eclipse type. |

For the first scenario, the SDK calls `EphemerisEclipses` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "time": "2024-04-01T00:00:00Z",
  "kind": "Solar",
  "operation": "Next",
  "eclipseType": "Any",
  "maxDays": 730
}
```

## Run it with an SDK

Run the commands from this repository. Replace `global-solar` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py global-solar
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs global-solar
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java global-solar
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . global-solar
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart global-solar
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php global-solar
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
