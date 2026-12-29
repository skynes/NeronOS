<img src="NeronOS-Source/app/src/neronos/res/drawable-nodpi/neron_dragon.webp" align="right" width="96" alt="Neron">

# NeronOS

**English** · [Русский](README.ru.md) · [简体中文](README.zh-CN.md)

NeronOS is a family of operating systems run by an AI assistant. You can control almost every feature of your device with your voice. We started with phones.

## NeronOS Mobile

“Turn on the flashlight.” Your phone can handle that command locally, without sending your voice to the cloud.

But other voice assistants can turn on a flashlight, too. So why build a whole operating system?

Imagine you’re traveling and want to watch your favorite show or a live stream. You tell your agent:

> Connect to the VPN and share my phone’s internet connection with the hotel TV over Wi-Fi.

Once the agent finds the TV on the local network, connects to it and sets it up on its own, you continue:

> Find the latest Spider-Man movie on a streaming service and play it on the TV.

Instead of switching between network settings, apps and the remote or figuring out how the TV works and what it can do, you just give the command. The AI agent does the rest (sets up the network, identifies the TV in your hotel room, connects to it, configures its network settings, starts your favorite movie or show and streams it from your phone to the TV, or plays it directly on the TV if it supports that option).

It sounds like hacking straight out of a spy movie or downright sorcery, but it’s only a small part of what AI can do for you.

NeronOS Mobile is an experimental mobile operating system based on Android and LineageOS. Neron has its own home screen and a system service.

That service performs actions that require permissions ordinary apps don’t have. If an action needs your approval, Neron asks for permission before carrying it out.

Neron handles simple commands right on your phone. For more complex tasks, you can connect Neron Cloud or your own AI agent with an OpenAI, Anthropic or Google subscription.

> You decide which phone features the agent can access. You can also lift all restrictions and grant it **Full Access** to make decisions and carry out your tasks.

NeronOS also supports MCP. You can connect your phone to your computer and use your own AI agent.

It can interact with the phone at the kernel level without any extra software or commands. It’s more efficient than using adb alone and much more powerful.

### How to try it

We’re testing NeronOS Mobile on the **Google Pixel** phones and several other devices.

The [NeronOS Mobile source code](https://github.com/skynes/neronos-mobile) and [Android client source code](https://github.com/skynes/neron-android) are already available.

This repository doesn’t contain prebuilt firmware images (they’re just a little too big for GitHub).

At [Neron.one](https://neron.one/), you can ask Neron to check whether your phone is compatible and help you build or install NeronOS firmware.

## What is Neron Cloud (also known as Neron.one)?

To use AI, you don’t need to rent your own server, choose between models, figure out which provider is best today or which offers the best value, or enter dozens of API keys…

Just open [Neron Cloud](https://neron.one/), give it a task and get the result you want.

We built this cloud hub to bring all the models and the latest technologies together on the best terms.

You can use Neron Cloud without installing NeronOS Mobile.

Likewise, you can use NeronOS without Neron Cloud. You can configure your own models and subscriptions and integrate Hermes or ClawBot into the system, whichever you’re used to…

One last thing we’d like to say:
our project is open and anyone can inspect it. We’ll do our best to make it accessible to everyone so that automating everyday chores like ordering a delivery or paying utility bills gives you precious hours back to spend with loved ones or on your own.

Support the project, share your ideas and try [Neron Cloud](https://neron.one/). You can use it to install [NeronOS](https://os.neron.one), suggest a feature or even build it yourself without knowing anything about programming.

And join us on the journey into a Brave New Digital World!
