---
title: Notes on design patterns
date: 2026-12-12 23:25:00 +0800
url: /programming/2026/12/12/design-patterns/
categories:
- programming
---

A database connection pool and a cache of character fonts both reuse objects.
The difference is that we borrow a connection and return it, while two characters can use the same font at the same time.
The first is an Object Pool; the second is a Flyweight.

I keep notes on design patterns for distinctions like this.
Here are the examples I use to tell them apart.

<!--more-->

## Creational patterns

### Three kinds of factory

Suppose we need to open a database connection without making every caller choose between PostgreSQL and SQL Server.

- A **Simple Factory** can take a database type and use a `switch` to create the connection. The decision is in one place. Adding a database type still means editing that switch.
- With **Factory Method**, a base class can implement a whole operation, such as running a migration, but leave `openConnection()` to a subclass. A PostgreSQL migration runner overrides that one method. It inherits the rest of the operation.
- An **Abstract Factory** is useful when we need several objects that go together. We give the migration runner a factory with `createConnection()` and `createCommand()` methods. A PostgreSQL factory returns a PostgreSQL connection and a command that works with it. To switch databases we pass in a different factory, not a different migration runner.

Factory Method leaves a construction step to a subclass. Abstract Factory keeps a family of products together.
If all we need is one switch, a Simple Factory is enough.

### Building, copying, and borrowing

A **Builder** is useful when constructing an object takes several steps.
For example, we can give a text converter a builder. The converter reads the input once, calling methods such as `addHeading()` and `addParagraph()` as it goes.
An HTML builder and a plain-text builder can follow the same steps and produce different results.

With **Prototype**, we already have an object close to the one we want.
We can copy a configured document and change its title instead of rebuilding it.
Note that if the copy and the original share a mutable list of paragraphs, editing the copy will also edit the original. The copy operation has to decide what to share.

An **Object Pool** lends out an existing object instead of making a copy.
A connection pool can roll back an unfinished transaction before lending the connection to the next caller.
When all connections are in use and the pool is at its limit, it can wait up to a timeout or reject the request. Opening another connection would defeat the limit.

### Singleton in Java

A **Singleton** provides one instance and a way to get it. In Java, a static field belongs to a particular class, so this does not guarantee one instance across different class loaders or different processes.
If we want lazy initialization, we can use a holder:

```java
final class Settings {
    private Settings() {}

    private static class Holder {
        static final Settings INSTANCE = new Settings();
    }

    static Settings getInstance() {
        return Holder.INSTANCE;
    }
}
```

The important part is when `Holder` is *initialized*, not when its class file is loaded.
The first call that reads `Holder.INSTANCE` triggers initialization. If two threads get there together, [Java's class initialization rules](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4.2) make the second wait until initialization finishes.
This makes the instance safe to obtain. It does not make later changes to the settings thread-safe.

## Behavioral patterns

### Who handles an event?

Consider a **Command** for pasting text. The command holds the text to paste and the editor that will receive it.
A toolbar button and a keyboard shortcut can invoke the same command without knowing how to edit the document.

With a **Chain of Responsibility**, the sender does not know which object will handle the event.
A key press can go to the focused text box first. If the text box does not handle it, the event goes to its parent.
Once a handler accepts the key press, it need not go any further.

**Observer** answers a different question: who else needs to *know* that the edit happened?
The word counter and the preview can both subscribe to document changes.
One observer updating the word count does not consume the notification intended for the other.

A **Mediator** is useful when the components have rules about each other.
For example, changing a calendar appointment might reschedule an alarm and update a dialog. We can put that rule in the mediator instead of having the calendar, alarm, and dialog call each other.

### What changes the behavior?

With **State**, the same operation can do different things over the lifetime of one object.
Calling `publish()` on a draft might submit it for review. Calling `publish()` after approval makes it visible to readers.
The caller still has the same document; it is the document's state that changed.

With **Strategy**, we choose an algorithm for a job.
An order can ask a tax calculator for the amount due. We supply the calculator for the applicable jurisdiction; the order does not need a branch for each tax rule.

With **Template Method**, the order of the steps stays fixed.
A data miner can open a file, extract records, analyze them, and save the result.
PDF and CSV subclasses override the extraction step. Unlike the tax calculator, we are not passing in a separate algorithm object; we are filling in a step of an inherited one.

### Saving and traversing a document

- **Memento:** Before an edit, the editor can save a snapshot of its text and cursor position. The history list stores the snapshot without interpreting it. To undo, it gives the snapshot back to the editor. A command records *what to do*; a memento records *what to restore*.
- **Iterator:** A caller can ask for the next paragraph without knowing whether the editor keeps paragraphs in a list or a tree. The iterator keeps track of the traversal position, so two searches need not share a cursor.
- **Visitor:** Each document element can accept an exporter and call the visitor method for its own type. An HTML exporter and a plain-text exporter can then handle headings and paragraphs differently. Adding another exporter is easy; adding a new element type means updating the visitors.
- **Null Object:** If notifications are optional, a silent notifier can implement `send()` by doing nothing. Callers need not check for `null`. This is only useful if doing nothing is a valid result; a missing required notifier should still be an error.

## Structural patterns

### Adapter, Decorator, and Proxy

These can all look like an object that holds another object. What matters is what the caller gets.

An **Adapter** changes the interface. For example, our application calls `send(message)`, but the vendor's SMS client takes a recipient and a request object. The adapter knows how to construct that request.

A **Decorator** keeps the interface and adds behavior. We can wrap a notifier to log each message before forwarding it. The caller still calls `send(message)`, and we can wrap the result again.

A **Proxy** also keeps the interface, but controls access to the real object.
For example, a viewer may have a long list of images and only display a few of them. Here is a lazy proxy for a single-threaded viewer:

```java
interface Image {
    void show();
}

final class ImageProxy implements Image {
    private final java.util.function.Supplier<Image> load;
    private Image real;

    ImageProxy(java.util.function.Supplier<Image> load) {
        this.load = load;
    }

    public void show() {
        if (real == null) {
            real = load.get();
        }
        real.show();
    }
}
```

We pass `() -> new Photo(path)` to the proxy, not a photo we have already loaded.
Building the list now opens no photos. Showing a photo twice loads it once.
The first `show()` still waits for the load; displaying a placeholder while it loads would require a separate asynchronous operation.

### Other ways to put objects together

- **Bridge:** A remote control holds a device and implements `mute()` in terms of `device.setVolume(0)`. Radios and televisions implement the device operations. We can add a new remote or a new device without writing a class for every remote and device combination.
- **Composite:** A file can report its size directly. A directory can report its size by summing the sizes of its children, which can themselves be directories. The caller uses the same operation for a file and a whole subtree.
- **Facade:** A video converter can expose `convert(input, format)` and coordinate codecs, audio mixing, and output files behind it. The caller gets one useful operation rather than having to learn the subsystem's order of calls.
- **Flyweight:** In a document, many characters can refer to the same immutable font description. The font family and size belong to the shared object (intrinsic state); the position belongs to each occurrence (extrinsic state). Unlike a pooled connection, the font does not have to be returned before the next character can use it.
