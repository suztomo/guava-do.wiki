# JProfiler IDE Integration

Use IDE Integration. This lets you to "Show Source" when exploring objects in heap. The integration creates a Safari-like button near "Run" or "Debug". This button is to invoke JProfiler integrated with IDE.

# 

# Heap Walker

To walk through object references and identify why these many objects are retained, Heap Walker gives the tree view of the object reference graph. An example with "incoming reference":

![](https://user-images.githubusercontent.com/28604/56972264-b0333f80-6b38-11e9-8eba-3ddd40b95b8e.png)

# Session Setting

## Filter

It is often "com.google" is implicitly excluded for profiling. You may need to explicitly set the filter.

## JVM exit action

When dealing with OutOfMemoryError, configure this so that the information is retained after JVM exits.



![screenshot of jprofiler](https://screenshot.googleplex.com/8BCuZ8J6b8Q.png)


# Analyze hprof file


