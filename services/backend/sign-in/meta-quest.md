---
description: Sign players on Quest headsets in with their Meta account.
---

# Meta Quest

Players on Quest sign in with their Meta account, without typing anything.

| | |
| --- | --- |
| Player id | `meta-quest:<hash>` |
| You need | A Meta Horizon app that Meta approved for the **User ID** feature |
| In the browser | No |

## Set it up at Meta

1. In the Meta developer dashboard, open your app's **API** page. Copy the **App ID** and the **App Secret**.
2. Complete **Data Use Checkup** for the feature **User ID**. Without it, every player's id is `0` and the sign-in is refused.

{% hint style="info" %}
**Plan a few days for Data Use Checkup.** Meta first asks you to verify your organization (or your own identity), to certify the app's age group, and for a privacy policy that covers the app. When it asks how you use User ID, pick **Use Multiplayer with Photon/Playfab**, which describes this sign-in.
{% endhint %}

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Meta Quest**. Enter the App ID and the App Secret, press **Save** and turn it on.

## In the game

Right before you sign in, get the user id and a nonce from Meta's Platform SDK, with `Users.GetLoggedInUser()` and `Users.GetUserProof()`:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.MetaQuest(userId, nonce, displayName: alias));
```

## Test on your own headset

Meta's SDK only starts for accounts that own the app, also in a development build. If it says `User is not entitled for appid`:

1. Sign Meta's **Developer Distribution Agreement**.
2. Upload a release build, signed with your own key, to a private release channel such as **Alpha**.
3. Invite the headset's account on the channel's **Users** tab, and accept the invite.

After that, you can sideload every build with the same key.

## Good to know

* **Pass the player's alias as the name,** because Meta doesn't give it to a server. The alias needs the feature **User Profile** in Data Use Checkup. Without it the alias is empty, and the sign-in still works.
* **If every sign-in is refused,** check the App Secret first. Meta gives the same answer for a wrong secret and a wrong player.
* **Use the Platform SDK version of the headset's system.** SDK 209 couldn't read the user on a Quest 2 with Horizon OS v81, and SDK 81.0.1 could.

## Next

* [Sign-in](README.md): the saved session, and adding a second way in.
* [PurrVoice](../../../tools/purrvoice-voice-chat/README.md): let players talk to each other.
