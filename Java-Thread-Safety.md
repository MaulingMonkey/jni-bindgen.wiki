### The Concern

* `javax.swing.*` documentation loudly heralds it's lack of thread safety
* Android APIs are often not thread safe / will throw exceptions if called from the wrong thread

Throwing a known exception is sound.  I'm not certain that certain reference races in Java, however, are.  Additionally, for types that *aren't* thread safe, it'd be nice to hint at this via `!Send` / `!Sync` in Rust code, even if not absolutely required for soundness.

### Java Annotations

* https://web.archive.org/web/20131026140133/http://checkthread.org/annotation-threadsafe.html
  * `@ThreadSafe`
  * `@ThreadSafe(supressErrors=true)`
  * `@ThreadConfined`
  * `@NotThreadSafe`
