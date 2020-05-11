# Introduction
Metal C++ API is designed to be very thin layer over Metal API. It is based on Metal's Objective-C implementation in a sense that all calls are redirected to that and memory management is based on reference counting. Additionally API names resemble the names in Objective-C, but methods are generally shorter because C++ supports method overloading by parameter type. Only when parameter type does not reflect the expectations from the argument, more verbose Objective-C style names are used for methods. The following is the information specific to the C++ API, this with the documentation of Metal's Objective-C API is all you need.

## Object creation and ownership 
In order to create an object of a class called 'SomeClass' you need to use 'SomeType::create*' set of static methods instead of standard allocation and constructor initialization pattern. All classes and protocols in Metal have corresponding '{class-name}/{protocol-name}Ref' C++ class in Metal C++ API. Objects of these classes can refer and keep alive objects in Metal. So each object of 'SomeType' in Metal is represented by another object in Metal C++ API having 'SomeTypeRef' type in C++ world. 

Example:
```
using namespace apple::metal;

// Create a render pass descriptor object
RenderPassDescriptorRef renderPassDescriptorRef = RenderPassDescriptor::create(); // 'renderPassDescriptorRef' is a strong reference to the actual object in Metal and keeps it alive

DeviceRef deviceRef;
assert(!deviceRef); // 'deviceRef' does not refer to any device

deviceRef = createSystemDefaultDevice();

// 'deviceRef' does refer to a device and keeps it alive
assert(deviceRef);

auto anotherDeviceRef = deviceRef;

// 'anotherDeviceRef' is another strong reference to the same object referred by 'deviceRef'. Now the object lifetime depends on two strong references 
assert(anotherDeviceRef);
assert(anotherDeviceRef == deviceRef);

auto myDeviceRef = std::move(anotherDeviceRef);

// 'myDeviceRef' took the ownership from 'anotherDeviceRef'
assert(myDeviceRef);
assert(myDeviceRef == deviceRef);

// 'anotherDeviceRef' does not refer to any device 
assert(!anotherDeviceRef);

```

All the rules of conversions between objects in the same class/protocol hierarchy are present C++ world as well. 

## Passing objects
Generally for passing objects of '*Ref' type reference semantics must be used as it will not cause incrementing/decrementing the reference count of underlying Objective-C objects. 
