---
description: "API reference of Cheetah for Godot. What marks a method or a field for the match."
version: ">=0.57.0"
---

# Attributes

To learn how to use this, read [Simulated scripts](../../simulated-code/simulated-scripts.md), [Commands: changing the match from UI](../../simulated-code/commands.md) or [Showing the match on screen](../../simulated-code/views.md).

## absolute

`#@absolute`

A guess of another player's input keeps the field. Write it on the line above a field.

## accumulate

`#@accumulate`

Adds up what is set of the field between two ticks. Write it on the line above a field.

## after

`#@after(_move)`

Runs it after another function, a class or a stage. Write it on the line above a function.

## before

`#@before(_move)`

Runs it before another function, a class or a stage. Write it on the line above a function.

## command

`#@command`

Lets a player's machine send the function. Write it on the line above a function.

## dev

`#@dev`

Keeps the command to development builds. Write it on the line above a function.

## dont_extrapolate

`#@dont_extrapolate`

A guess of another player's input lets go of the field. Write it on the line above a field.

## local

`#@local`

Runs it on this machine. Write it on the line above a function.

## match_result

`#@match_result`

Makes the static variable a part of what the match came to. Write it on the line above a field.

## on

`#@on(damaged)`

Runs the function when a signal is emitted. Write it on the line above a function.

## on_changed

`#@on_changed(hp)`

Runs the function when a field changes. Write it on the line above a function.

## position

`#@position`

Smooths corrections of the field. Write it on the line above a field.

## precision

`#@precision(0.01)`

How fine a TrackedTransform is sent, in metres. Write it on the line above a field.

## rotation

`#@rotation`

Smooths corrections of the field along the shortest turn. Write it on the line above a field.

## secret

`#@secret`

Keeps the command on the server. Write it on the line above a function.

## sender

`#@sender`

Anyone sends the command, and its first parameter is who did. Write it on the line above a function.

## simulate

`#@simulate`

Runs the function every tick. Write it on the line above a function.

## verified

`#@verified`

Runs it once the server confirmed it. Write it on the line above a function.

## view_call

`#@view_call`

Lets simulated code call a function of this machine. Write it on the line above a function.

## with_ownership

`#@with_ownership`

Only the owner sends the command. Write it on the line above a function.
