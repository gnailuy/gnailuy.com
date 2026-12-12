---
title: "Design patterns: a reading list"
date: 2026-12-12 23:25:00 +0800
url: /programming/2026/12/12/design-patterns/
categories:
- programming
---

Design patterns are reusable solutions to common software design problems. This reading list groups them into creational, behavioral, and structural patterns. The code examples show how the objects work together; imports and application-specific details are omitted.

<!--more-->

- **Creational:** [Singleton](#singleton), [Simple factory](#simple-factory), [Factory method](#factory-method), [Abstract factory](#abstract-factory), [Builder](#builder), [Prototype](#prototype), [Object pool](#object-pool).
- **Behavioral:** [Chain of responsibility](#chain-of-responsibility), [Command](#command), [Iterator](#iterator), [Mediator](#mediator), [Memento](#memento), [Observer](#observer), [State](#state), [Strategy](#strategy), [Template method](#template-method), [Visitor](#visitor), [Null object](#null-object).
- **Structural:** [Adapter](#adapter), [Bridge](#bridge), [Composite](#composite), [Decorator](#decorator), [Facade](#facade), [Flyweight](#flyweight), [Proxy](#proxy).

## Creational design patterns

### Singleton

Provide one shared instance and a global access point to it. Common uses include loggers, configuration objects, and shared resources. In Java, a private constructor prevents callers from creating instances directly. There are several ways to implement `getInstance()`:

- **Lazy initialization:** Create the instance on first use. With double-checked locking, the second check inside the lock prevents duplicate construction, and the `volatile` field makes the initialized instance visible to readers outside the lock. Synchronizing the whole getter is simpler, but every call acquires the lock.
- **Eager initialization:** Assign the instance to a `static final` field when the class is initialized. The instance may be created even if nobody calls the getter.
- **On-demand holder:** Put the instance in a static nested class. The first read of its `INSTANCE` field initializes the holder. Java synchronizes class initialization, so the getter does not need its own lock.

```java
public class OnDemandLazySingleton {
    private OnDemandLazySingleton() {
    }

    private static class SingletonHolder {
        private static final OnDemandLazySingleton INSTANCE = new OnDemandLazySingleton();
    }

    public static OnDemandLazySingleton getInstance() {
        return SingletonHolder.INSTANCE;
    }
}
```

The instance is shared within the defining class loader, not across processes. Safe initialization does not make later changes to its state thread-safe.

### Simple factory

Create a product without exposing its constructor to the client. The client asks the factory for a product type and uses the returned `Product` interface. In a switch-based factory, adding a new type still requires a new case.

```java
public Product createProduct(ProductType type) {
    switch (type) {
        case A:
            return new ProductA();
        case B:
            return new ProductB();
        default:
            return new DefaultProduct();
    }
}
```

### Factory method

Let subclasses decide which concrete product to create. The base factory can implement operations on the product without knowing its concrete class. Here `useTheProduct()` is shared; `FactoryA` and `FactoryB` supply different implementations of `createProduct()`.

```java
public abstract class Factory {
    public abstract Product createProduct();

    public void useTheProduct() {
        Product product = createProduct();
        // Use the product
    }
}

public class FactoryA extends Factory {
    public Product createProduct() {
        return new ProductA();
    }
}
```

### Abstract factory

Provide an interface for creating a family of related products. A database factory creates both a connection and a command. The PostgreSQL factory returns PostgreSQL implementations of both; the SQL Server factory returns its own pair. The client uses products from the same family together.

```java
public abstract class DatabaseFactory {
    public abstract DatabaseConnection createConnection();
    public abstract DatabaseCommand createCommand();
}
```

Adding another database family does not change this interface. Adding another kind of product usually changes every factory.

### Builder

Separate the steps of building an object from the representation of the result. A builder provides the individual steps and a method to get the finished object. A director can then apply the same sequence of steps to different builders.

```java
public ICar buildCar(ICarBuilder builder) {
    builder.setCarColor("Red");
    builder.setCarWheels(4);
    return builder.getCar();
}
```

A string builder accumulates characters with `append()` before producing a string with `toString()`. A [text converter](https://www.oodesign.com/builder-pattern#text-converting-example) is another example.

### Prototype

Create an object by copying an existing instance. This is useful when the client does not know how the instance was constructed, or when constructing another one would repeat expensive work such as database or network access. The prototype decides which fields to copy and which can be shared.

```java
public Prototype clone() {
    Prototype copy = new Prototype();
    copy.label = label; // Strings are immutable; sharing this reference is safe.
    return copy;
}
```

### Object pool

Reuse objects that are expensive to create. A connection pool, for example, lends a connection to one borrower at a time. If none are available, the pool can create one up to its limit. At the limit it can wait with a timeout or reject the request.

```java
public interface IResourcePool {
    public IResource acquireResource();
    public void releaseResource(IResource resource);
}
```

The client returns the resource after use. Before lending it again, the pool resets any borrower-specific state or discards the resource if it is broken.

## Behavioral design patterns

### Chain of responsibility

Give several handlers a chance to process a request without making the sender choose a receiver. Each handler can handle the request and stop, or pass it to its successor. Web request handlers, GUI event propagation, and order processing can use this structure.

```java
protected void handleRequest(Request request) {
    if (request.Type == RequestType.A) {
        // Handle the request
        return;
    }

    if (successor != null) {
        successor.handleRequest(request);
    }
}
```

### Command

Represent a request as an object. A button can hold a Copy command and call `execute()` when clicked. The button does not need to know the business logic: the command holds the receiver and the parameter needed to perform the operation.

```java
public class ConcreteCommand implements ICommand {
    private IReceiver receiver;
    private String parameter;

    public ConcreteCommand(IReceiver receiver, String parameter) {
        this.receiver = receiver;
        this.parameter = parameter;
    }

    public void execute() {
        this.receiver.operation(this.parameter);
    }
}
```

Commands can also be queued or scheduled. An undoable command needs enough information to reverse the operation or restore the previous state.

### Iterator

Traverse a collection without exposing whether it is implemented as a list, stack, tree, or map. The iterator keeps the traversal position separate from the collection.

```java
public class ConcreteCollection<T> implements Iterable<T> {
    private final List<T> elements = new ArrayList<>();

    @Override
    public Iterator<T> iterator() {
        return elements.iterator(); // Each traversal gets its own position.
    }
}
```

### Mediator

Move the communication between components into one object. Instead of the alarm and calendar calling each other, each reports its event to the mediator. The mediator knows which components to call. For an alarm event, its handler is:

```java
private void doAlarmEvent() {
    this.alarm.doAlarm();
    this.calendar.doCalendar();
}
```

This keeps the coordination rule out of the individual components. GUI libraries and chat applications are common uses.

### Memento

Save and restore an object's state without exposing its representation. The *originator* creates the snapshot and knows how to restore it. The *caretaker* keeps the snapshot but does not need to read its contents. In the editor example, the editor owns the text and cursor position, while `History` manages undo:

```java
public class History {
    private final Deque<Editor.Memento> snapshots = new ArrayDeque<>();

    public void save(Editor editor) {
        snapshots.push(editor.makeSnapshot());
    }

    public void undo(Editor editor) {
        if (!snapshots.isEmpty()) editor.restore(snapshots.pop());
    }
}
```

In C#, the editor can keep the snapshot in an immutable record rather than serializing the editor:

```csharp
public class Editor
{
    public interface IMemento { }
    private sealed record Snapshot(string Text, int Cursor) : IMemento;
    private string text = "";
    private int cursor;

    public IMemento Save() => new Snapshot(text, cursor);

    public void Restore(IMemento saved)
    {
        if (saved is not Snapshot snapshot)
            throw new System.ArgumentException("Expected an editor snapshot.", nameof(saved));
        (text, cursor) = (snapshot.Text, snapshot.Cursor);
    }
}
```

### Observer

Let observers subscribe to a subject. The subject provides methods to register and remove observers. When its data changes, it calls `update()` on the registered observers. This is useful for GUI events and notifications.

```java
public void notifyObservers() {
    Event event = data;
    for (Observer o : new ArrayList<>(observers)) {
        o.update(event);
    }
}
```

### State

Let an object's behavior change with its internal state. A document delegates `render()` and `publish()` to its current state. If an administrator publishes a draft, it moves directly to the published state. Otherwise it goes to moderation:

```java
public void publish() {
    if (context.user.isAdmin()) {
        context.changeState(new PublishedState(context));
    } else {
        context.changeState(new ModerationState(context));
    }
}
```

In moderation, only an administrator can publish. In the published state, `publish()` does nothing. The client calls the same method in all three cases.

### Strategy

Define interchangeable algorithms behind one interface. A sales order uses a `TaxCalculator` rather than implementing each tax rule itself. A flat-rate calculator multiplies the taxable amount by its rate; a tax-exempt calculator returns zero. The order only delegates the call:

```java
public class SalesOrder {
    private TaxCalculator taxCalculator;

    public SalesOrder(TaxCalculator taxCalculator) {
        this.taxCalculator = taxCalculator;
    }

    public double calculateTax(Context context) {
        return this.taxCalculator.calculateTax(context);
    }
}
```

### Template method

Define the sequence of an algorithm in a base class and let subclasses implement specific steps. A data miner can share the steps for opening a file, analyzing the data, and saving the result. PDF and CSV miners implement their own extraction and parsing.

```java
public final void run(String path) {
    var file = openFile(path);
    var rawData = extractData(file);
    var data = parseData(rawData);
    var analysis = analyzeData(data);
    saveResult(analysis);
}
```

### Visitor

Add an operation, such as exporting, without putting it into every element class. Each element implements `accept(visitor)` by calling `visitor.visit(this)`. The visitor interface provides a method for each element type:

```java
public interface Visitor {
    public void visit(ElementA e);
    public void visit(ElementB e);
}
```

A concrete visitor can call `featureA()` for `ElementA` and `featureB()` for `ElementB`. Compilers and data extractors can use visitors to keep operations separate from the elements they act on.

### Null object

When doing nothing is a valid operation, represent it with an object that implements the same interface. The client can call `operate()` without checking for `null`. In this example, a negative ID selects the no-op implementation:

```java
private static Operation createOperation(int id) {
    if (id < 0) {
        return new NullOperation();
    }

    return new ConcreteOperation();
}
```

`NullOperation.operate()` has an empty body. It should not be used to hide an error.

## Structural design patterns

### Adapter

Make an existing service usable through the interface the client expects. The adapter implements the target interface, converts the input to the service's data type, calls the service, and converts the result back. This is useful when wrapping a vendor system.

```java
public Result method(Data data) {
    return convertToClientResult(
        adaptee.serviceMethod(convertToServiceData(data))
    );
}
```

### Bridge

Separate an abstraction from its implementation so the two can vary independently. A remote control holds a `Device`. Radios and televisions implement the device operations; basic and advanced remotes use those operations to provide their controls.

```java
public class AdvancedRemote extends Remote {
    public AdvancedRemote(Device device) {
        super(device);
    }

    public void mute() {
        device.setVolume(0);
    }
}
```

### Composite

Represent a tree through an interface shared by leaves and containers. In a file hierarchy, a leaf returns its size in bytes. A directory can use the same `size()` method on each child, whether the child is a file or another directory:

```java
public long size() {
    long total = 0;
    for (Component child : children) total += child.size();
    return total;
}
```

### Decorator

Add behavior at runtime by wrapping an object without changing its interface. Each notifier decorator forwards `send()` to the notifier it wraps and can perform another action before or after forwarding. For example, the SMS decorator adds one delivery channel:

```java
public class SmsDecorator extends BaseDecorator {
    public SmsDecorator(Notifier notifier) {
        super(notifier);
    }

    public void send(String message) {
        super.send(message);
        sendSms(message);
    }
}
```

Email and Slack decorators can be stacked the same way. The client still makes one call to `send()`.

### Facade

Expose a simpler interface to a complex subsystem. The video converter presents one `convertVideo()` method. The facade handles loading the file, choosing a codec and audio mixer, compressing the output, and saving it:

```java
public void convertVideo(String filename, String format) {
    // The facade coordinates the subsystem calls.
    File file = converter.loadFile(filename);
    Codec codec = converter.loadCodec(format);
    AudioMixer mixer = converter.loadAudioMixer(format);
    Compression compression = converter.loadCompression(codec, mixer);
    converter.saveFormat(compression.encode(file));
}
```

### Flyweight

Save memory when many similar objects can share part of their state. The *intrinsic* state belongs to the shared flyweight. The *extrinsic* state belongs to each context and is passed to the flyweight when an operation runs.

The factory reuses flyweights by intrinsic state. An immutable key with stable equality and hash codes allows equivalent state to find the same cached object:

```java
public class FlyweightFactory {
    private final Map<State, Flyweight> cache = new HashMap<>();

    public Flyweight getFlyweight(State intrinsicState) {
        return cache.computeIfAbsent(intrinsicState, Flyweight::new);
    }
}
```

### Proxy

Use an object with the same interface as the real object to control access to it. Common uses include:

- A **remote proxy** handles the connection and the encoding and decoding needed to call a remote object.
- A **virtual proxy** defers creating an expensive object until it is needed.
- A **protection proxy** checks whether the caller is allowed to access the object.
- A **smart proxy** performs work such as bookkeeping, auditing, or locking around a call.

The image proxy is a virtual proxy. It takes a supplier rather than an already loaded image. In a single-threaded viewer, the first `showImage()` loads the photo and later calls reuse it:

```java
public class ImageProxy implements Image {
    private final Supplier<Image> load;
    private Image real;

    public ImageProxy(Supplier<Image> load) {
        this.load = load;
    }

    @Override
    public void showImage() {
        if (real == null) {
            real = load.get();
        }

        this.real.showImage();
    }
}
```

Lazy loading does not make the display asynchronous. Showing a placeholder while the photo loads would also require a background load and a redraw.
