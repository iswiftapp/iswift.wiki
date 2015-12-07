### Does it convert code blocks?

No, it doesn't. As of version 2.2, iSwift recognizes only valid Objective-C programs - something that would normally compile in Xcode.

**Example - This is *not* a "valid program":**

```objective-c
NSLog(@"Hello there!");
```

**Example - This *is* a "valid program":**

```objective-c
@implementation someClass

- (void)someFunction {
    NSLog(@"Hello there!");
}

@end
```
