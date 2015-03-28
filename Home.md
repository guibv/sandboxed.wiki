# Building

First of all, you will need [GTest](http://code.google.com/p/googletest/) and [GMock](http://code.google.com/p/gmock/) to compile **Sandboxed**. There are plans to include them in the package, but for better support of your testing environment, it is recommended to download and compile both for your own.

Second, you will need [CMake](http://www.cmake.org/). Please be sure to have the newest version available, at least some version **2.8.x**.

Third, we recommend you to build it under Visual Studio 2005 or Visual Studio 2008. You can use the **Express** flavours if you like, but these last versions does not support to debug running processes, so it could be annoying to develop multiprocess software using these. You could compile Sandboxed under **Cygwin/Mingw**, but please don't fire me if something goes wrong with your build: we simply doesn't support them yet.


# Usage

In your `main` function, do something like this (exception handling was removed):

```c++
#include <sandboxed/platform.h>
#include <sandboxed/broker.h>
#include <sandboxed/target.h>

int main(int argc, char **argv) {
    sandboxed::Platform platform;

    if (sandboxed::Broker::instance()) { // execute broker code

        // Initialize Broker
        sandboxed::Broker *broker =
            sandboxed::Broker::instance();
        broker->initialize();

        // Create the target policy and initialize it
        sandboxed::TargetPolicy *policy =
            sandboxed::Broker::instance()->createPolicy();
        // ...initialize target policy

        // Spawn a new target process
        sandboxed::TargetProcess *process =
            sandboxed::Broker::instance()->spawnTarget(args, policy);

        // Wait for target process RPC connection
        process->client()->waitForConnection();

        // Do something with the target process

        delete process;
    }
    else { // execute target code

        // Initialize Target
        sandboxed::Target *target =
            sandboxed::Target::instance();
        target->initialize();

        // Wait for broker RPC connection
        target->client()->waitForConnection();

        // Probably initialize some unprotected code here

        // Lower the access token
        target->lowerToken();

        // Execute sandboxed code here

        // Shutdown target
        target->shutdown();
    }

    return 0;
}
```

When you need to make remote calls, you should use the `RPC::ClientCall` and `RPC::ServerCall` facilities. To declare a remote call (client-side of the called function), do the following:

```c++
    RPC::ClientCall<bool(int)> remoteCall("remoteCall");
```

When you need to call the remote function, just pass in the target process client endpoint:

```c++
    remoteCall(target->client());
```

If you need to _broadcast_ the same call to multiple targets, do something like the following:

```c++
    for (it = processes.begin(); it != processes.end(); ++it)
        remoteCall((*it)->client());
```

In the server-side, create the remote function like:

```c++
class TargetObject {
public:
    bool remoteCall(int i) { return (i % 2) == 1 ? true : false; }
};

void target()
{
    sandboxed::Target *target =
        sandboxed::Target::instance();

    TargetObject object;

    target->server()->registerCallback("remoteCall",
        new RPC::ServerCall<bool(int)>(
            &object, &TargetObject::remoteCall));
}
```

# Qt Usage

You need to mix in the `sandboxed::Platform` event loop in Qt main thread event loop to send/receive remote procedure calls.

The simplest way to accomplish this is to create a `QTimer` and peek for events in each timer tick.

```c++
#include <QObject>
#include <QTimer>
#include <QApplication>

#include <sandboxed/platform.h>
#include <sandboxed/broker.h>

class SandboxedEventLoop : public QObject {
    Q_OBJECT
public:
    SandboxedEventLoop() {
        QObject::connect(&timer_, SIGNAL(timeout()),
            this, SLOT(processEvents()));
        timer_.start(10);
    }

public slots:
    void processEvents() {
        sandboxed::Platform::instance()->peekEvents();
    }

private:
    QTimer timer_;
};
```