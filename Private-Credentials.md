We're using [**agora**](https://agora.io) to provide live guided meditation to those impacted by incarceration.

Agora gives us 10,000 minutes of livestreaming for free each month—it'd be nice to keep our access tokens secure so we don't get milked dry by random people on the internet.

<br>

## How to Access: Step-by-step

### If you haven't cloned this repository yet

You can do it with the following command:

```sh
git clone --recursive https://github.com/theheartcenter-one/thc.git
```

<br>

### If you cloned it previously

#### 1. Double-check that it's up-to-date

Navigate into the repository's root folder: something like `cd path/to/thc/`

```sh
git checkout main
git fetch && git pull
```

#### 2. Load the submodule

```sh
git submodule init && git submodule update
```

<br>

## Updating the submodule

If you've already loaded the submodule, but an object from `AgoraCredentials` or `FirebaseCredentials` is causing issues, you can do the same process without `git submodule init`:

#### 1. Double-check that the main repo is up-to-date

Navigate into the repository's root folder: something like `cd path/to/thc/`

```sh
git checkout main
git fetch && git pull
```

#### 2. Update the submodule

```sh
git submodule update
```

<br>

## Troubleshooting

If you're running into issues, feel free to reach out on Slack (since we probably just forgot to give you access).