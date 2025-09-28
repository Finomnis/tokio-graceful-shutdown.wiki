
# Migration Guide: SubsystemHandle Parameter Change

## Overview
This release changes `SubsystemHandle` parameters from owned values to mutable references (`&mut SubsystemHandle`). This is in-line with the already existing limitation that the handle may not be stored outside of the subsystem and must be dropped after the subsystem exits.

## Breaking Changes Summary

### 1. All subsystem functions must now take the subsystem handle by reference.
**Before:**
```rust
async fn my_subsystem(subsys: SubsystemHandle) -> Result<()> {
    // ...
}
```

**After:**
```rust
async fn my_subsystem(subsys: &mut SubsystemHandle) -> Result<()> {
    // ...
}
```

### 2. All subsystem closures must now add an explicit parameter annotation.

This includes the closure for `Toplevel::new`.

**Before:**
```rust
Toplevel::new(async |s| {
    s.start(SubsystemBuilder::new("MySubsys", my_subsystem));
})
```

**After:**
```rust
Toplevel::new(async |s: &mut SubsystemHandle| {
    s.start(SubsystemBuilder::new("MySubsys", my_subsystem));
})
```

### 3. `cancel_on_shutdown` still takes its handle parameter by reference.

This means all calls to it now need to be done without the `&`.

**Before:**
```rust
async fn my_subsystem(subsys: SubsystemHandle) -> Result<()> {
    my_task().cancel_on_shutdown(&subsys).await
}
```

**After:**
```rust
async fn my_subsystem(subsys: &mut SubsystemHandle) -> Result<()> {
    my_task().cancel_on_shutdown(subsys).await  // Remove & operator
}
```


## Troubleshooting Common Issues

### Issue 1: Lifetime Issues with Async Closures
**Solution:** Use the async shim wrapper pattern:
```rust
// Instead of:
SubsystemBuilder::new("name", |s: &mut SubsystemHandle| my_function(s))

// Use:
SubsystemBuilder::new("name", async |s: &mut SubsystemHandle| {
    my_function(s).await
})
```
