## How to Access: Step-by-step

#### 1. Fetch the up-to-date codebase

If you haven't cloned the [main app repository](https://github.com/theheartcenter-one/thc) yet, you can do it with this command:

```sh
git clone https://github.com/theheartcenter-one/thc.git
cd thc/
```

If you've cloned it previously, you can double-check that it's up-to-date:

```sh
cd thc/
git fetch && git pull
```

#### 2. Load the submodule

```sh
git submodule init && git submodule update
```

<br>

And that's it!

If you're running into issues, feel free to reach out on Slack (since we probably just forgot to give you access).