---
title: Design patterns with examples
date: 2026-12-12 23:25:00 +0800
url: /programming/2026/12/12/design-patterns/
categories:
- programming
---

When I press Ctrl+V in a text editor, the editor has a few decisions to make. Which control should receive the key press? What does Paste do if some text is already selected? What should Undo restore afterward?

Design patterns give us names for solutions to recurring problems like these. This is a brief introduction to the 25 patterns in my notes. I have grouped them by what we need to do: create objects, organize their behavior, or put them together.

<!--more-->

## Creational patterns

### Singleton

Suppose several parts of a program need the same application settings. A Singleton gives them one instance and a common way to obtain it. In Java, a private constructor prevents callers from constructing another instance in the usual way. A static holder lets us wait until the first request before creating it:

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

The first read of `Holder.INSTANCE` initializes the holder. [Java synchronizes class initialization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.4.2), so two threads asking at the same time get the same instance. That guarantee does not make later changes to the settings thread-safe. If the goal is only to share settings, creating them at startup and passing them to callers also works.

### Simple Factory

A migration tool reads the database type from its configuration. We could make each caller check the type before constructing a connection. A Simple Factory puts that choice in one place instead: `openConnection(POSTGRES)` returns a PostgreSQL connection, but the caller works with the common connection interface. Adding SQL Server means editing the factory, not every place that opens a connection.

### Factory Method

Now suppose the tool provides a base migration runner. Applying a migration always follows the same steps: open a connection, run the migration, and close the connection. The runner implements those steps but calls an overridable `openConnection()` method. A PostgreSQL runner overrides that method to supply its connection. Here the subclass makes the choice; the shared migration code has no switch on database type.

### Abstract Factory

Sometimes choosing one product is not enough. Suppose a database library has both a connection and a bulk writer, and each writer needs its own provider's connection. We can pass the importer a factory with two methods: `openConnection()` and `createBulkWriter()`. A PostgreSQL factory supplies a matching pair; a SQL Server factory supplies another. Adding a provider leaves the importer alone. Adding a *third kind of product* means updating the factory interface and its implementations.

### Builder

A text converter reads headings and paragraphs in order. We want HTML output today and plain text tomorrow, without writing the parser twice. The parser can call `builder.heading(text)` and `builder.paragraph(text)` as it reads. An HTML builder wraps a heading in tags; a plain-text builder puts it on a line of its own. At the end we ask the builder for the result. The parser knows the construction steps but not the representation.

### Prototype

To create a report, we can start with one that already has the right page layout, styles, and headings. This report is the prototype: we copy it, then edit the copy instead of reconstructing it from a list of settings. The important part is deciding what to copy. Both reports can refer to the same immutable font description. If they share a mutable list of headings, renaming a heading in the new report may also change the template.

### Object Pool

Opening a database connection may require a network round trip and authentication. A pool keeps connections open and lends them to callers. When a caller finishes, it returns the connection so that another caller can use it.

Returning a connection is different from putting it straight back on the available list. If the caller left a transaction open, the pool needs to roll it back or discard the connection. If every connection is in use and the pool has reached its limit, a new borrower can wait or time out.

## Behavioral patterns

### Chain of Responsibility

When a key press arrives, the window does not necessarily know which control can handle it. It can start with the focused text box. If the text box recognizes Ctrl+V, it handles the event and stops. Otherwise it passes the event to its parent, which may recognize a window shortcut. Each handler knows how to reach the next one; the sender does not need a list of rules for every control.

### Command

The Edit menu and Ctrl+V should paste text the same way. A Paste command represents the request as an object: it holds the target editor and the text to insert, and exposes `execute()`. Both controls can invoke it. We can also queue that request. If we want the queued command to paste what was on the clipboard *when the user pressed the key*, we capture the text then, not when `execute()` eventually runs.

### Iterator

A word counter needs the document's paragraphs in reading order. It should not have to know whether the editor keeps them in an array or in a tree of sections. An iterator keeps the traversal position and supplies the next paragraph on request. The word counter and a search operation can each obtain an iterator and advance at their own pace without moving the editor's cursor.

### Mediator

In a calendar dialog, changing an appointment time may move its alarm and enable the Save button. If each control calls the other controls directly, even a small change requires knowing how the whole dialog works. Instead, the time picker tells a mediator that the time changed. The mediator applies the dialog rule and updates the alarm and button. The time picker no longer needs a reference to either one.

### Memento

Suppose Paste replaces selected text. Deleting the newly pasted characters is not enough to undo it: we also need the old text and selection. Before making the edit, the editor can create a memento containing that state. The history stack stores it without looking inside:

```text
history.push(editor.snapshot())
editor.replaceSelection(pastedText)

# Undo
editor.restore(history.pop())
```

The editor knows what belongs in a snapshot and how to restore it. History only knows the order of the snapshots. A Command records what to do; a Memento can supply the state needed to undo it.

### Observer

Once an edit is complete, both the preview and the word counter need to know about it. They subscribe to document changes. The document notifies the current subscribers without knowing how either one updates its view. Closing the preview should end its subscription. Unlike the key-press chain, notifying the word counter does not consume the event: the preview needs it too.

### State

A document has a `publish()` operation. On a draft, it submits the document for review. On a document awaiting review, an authorized reviewer can use it to release the document. With State, the document delegates the call to its current state object. The draft state can replace itself with the review state when submission succeeds. The caller still has the same document; what the next call does depends on that transition.

### Strategy

A sales order needs a tax amount, but the rule is not the same for every sale. We can give the order a calculator and have it call `calculator.tax(amount)`. A flat-rate calculator multiplies the amount by a rate; a tax-exempt calculator returns zero. The order can use either without changing its total calculation. Unlike a document moving from draft to review, one tax rule does not turn into the next. We select the rule that applies to this sale.

### Template Method

A data miner opens an input file, extracts records, analyzes them, and saves the result. CSV and PDF miners need different extraction code, but they should not each implement the whole sequence. The base class defines `run()` and calls `extractRecords()` at the appropriate step. Each subclass implements that step. Factory Method can be one step of a Template Method when the part that varies is which object to create.

### Visitor

Suppose an editor already has `Heading`, `Paragraph`, and `Image` elements. We want to export them to HTML without adding HTML code to each class. Each element accepts a visitor. Inside `Heading.accept(visitor)`, the call `visitor.visit(this)` selects the heading-specific method; inside `Image`, it selects the image-specific one. An HTML visitor writes tags and a plain-text visitor need not. Adding an exporter is easy. Adding a new element type means teaching the visitors how to handle it.

### Null Object

Some jobs send a completion notification and some intentionally send none. Instead of making each job test whether its notifier is `null`, give it a notifier whose `send()` does nothing. The job still makes the same call. This is useful when silence is a valid choice. If an operator asked for alerts and the configured destination is missing, a silent notifier would hide a configuration error.

## Structural patterns

### Adapter

Our application expects a notifier with `send(message)`. An SMS vendor expects a phone number and a request object. An adapter implements our `send` interface, keeps the configured number, and builds the vendor request when called. The vendor does not have to change its API, and callers do not have to import the vendor's request type.

### Bridge

Suppose we have basic and advanced remote controls, each of which should work with both a radio and a television. Instead of writing a class for every remote and device combination, let a remote hold a `Device`. The advanced remote implements `mute()` by calling `device.setVolume(0)`. Adding a new device means implementing the device operations once. The bridge is the device interface: the controls on one side and the hardware on the other can evolve separately.

### Composite

To find the total size of a directory, we need to handle both files and subdirectories. Give both a `size()` operation. A file returns its byte count. A directory sums `child.size()` for each of its children; a child directory does the same for its own children. The recursion belongs to the directory, so the caller can ask for the size of one file or a whole subtree with the same call.

### Decorator

Sometimes a notification should go to more than one place. A decorator implements the same notifier interface as the object it wraps. For example, an SMS decorator forwards the message and also sends a text. We can add it to an email notifier for one job without changing how other jobs send email.

```text
notifier = SmsDecorator(EmailNotifier())
notifier.send("Import complete")
```

The caller still sees one notifier. Unlike the SMS adapter, the decorator is not translating between two interfaces; it is adding a delivery channel.

### Facade

Converting a video involves opening the input, choosing codecs, mixing audio, and writing the output. Most callers want `convert(input, "mp4")`, not control over all those steps. A facade exposes that operation and coordinates the subsystem behind it. The codec and mixer APIs can remain available to a caller that really does need the individual controls.

### Flyweight

A long document may contain thousands of characters set in the same font. Storing a separate font description for every character wastes memory. Instead, we can look up an immutable description by family, size, and weight and share it. Those properties are the *intrinsic* state. The position at which we draw a character is *extrinsic*: the caller supplies it for this occurrence. Unlike a pooled connection, a font does not need to be returned before someone else can use it.

### Proxy

A photo viewer can build a list of images without opening every file. Give each list entry a proxy that implements the same `show()` operation as a real image. The proxy keeps the path. On the first `show()` it loads the photo, remembers it, and delegates the display; later calls reuse it.

The detail that makes this work is passing the proxy a *path*, not a photo we have already loaded. This defers the cost until first use. It does not make loading asynchronous: if we want a placeholder while the file loads, we still need to arrange a background load and a redraw.

Back in the editor, one paste can involve a chain to find the handler, a command to perform the edit, a memento to undo it, and observers to update the views. That does not mean a Paste button needs four patterns on day one. If the button just inserts text, a method is enough. When a second control needs the same action, or Undo needs the old selection, we have a specific reason to introduce one.
