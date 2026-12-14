# 🌘 Solar & Lunar Eclipses · VedAstro Ephemeris

![The April 2024 global solar eclipse timeline from partial start to partial end](./docs/example.png)

Find solar and lunar eclipses and read their contact times. Compare global results with a local observing site using runnable VedAstro SDK examples.

**[Try the API builder ↗](https://vedastro.org/Swiss-Ephemeris-Solar-Lunar-Eclipse-Times-Free-API-Builder.html)** · [Pick a scenario](#-pick-a-scenario) · [Run an example](#-run-an-example) · [Read a result](#-read-a-result)

## Which part of an eclipse will my site see?

During a solar eclipse the Moon’s shadow crosses Earth. During a lunar eclipse the Moon passes through Earth’s shadow. A worldwide event listing can tell an almanac editor when an eclipse occurs, while a local program needs the timing and visibility for its audience. [Swiss Ephemeris local solar eclipse contacts and circumstances](https://www.astro.com/swisseph/swephprg.htm#swe_sol_eclipse_when_loc).

### Writing a local eclipse timetable

Search globally to identify the event. Repeat the search with the observing site and use its available contacts to label the phases. For a solar eclipse, a place outside the path of totality may see only a partial eclipse. Keep the global maximum separate from the time of greatest eclipse at the site.

For a production integration, see [API pricing and key purchase options](https://vedastro.org/Developer-API-Pricing.html).

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py global-solar
```

**Node.js 22+**

```sh
npm ci
node run.cjs global-solar
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **When and where was the maximum of the next solar eclipse after April 1, 2024?**
   Run `global-solar`. Read the global event and maximum location.

2. **What were the contact times for the same eclipse in Dallas?**
   Run `dallas-solar`. Read event and contacts for the observer coordinates.

3. **When was the next lunar eclipse after August 2024?**
   Run `global-lunar`. Read the type and timing. Available contacts depend on the eclipse type.

4. **When was the next annular solar eclipse after June 2023?**
   Run `annular-eclipse-search`. Read the event date and confirm the returned eclipse type.

5. **Which solar eclipse comes before the start of June 2024?**
   Run `previous-solar-eclipse`. Use the last matching event before the input date.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 📊 Read a result

**When and where was the maximum of the next solar eclipse after April 1, 2024?**

Read the global event and maximum location. Here is a shortened result from the live API. Decimals are rounded for readability.

```json
{
  "kind": "Solar",
  "type": "Total",
  "event": {
    "utc": {
      "year": 2024,
      "month": 4,
      "day": 8,
      "hour": 18,
      "minute": 17,
      "second": 23.57471
    }
  },
  "maximumLocation": {
    "longitudeDegrees": -104.16961569,
    "latitudeDegrees": 25.28885876
  }
}
```

<details>
<summary>See the inputs for this request</summary>

The SDK calls `EphemerisEclipses` with these inputs.

```json
{
  "time": "2024-04-01T00:00:00Z",
  "kind": "Solar",
  "operation": "Next",
  "eclipseType": "Any",
  "maxDays": 730
}
```

</details>

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java global-solar
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . global-solar
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart global-solar
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php global-solar
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)
