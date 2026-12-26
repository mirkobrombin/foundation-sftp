# sftp

Works with the files of a server over [ssh](https://github.com/mirkobrombin/foundation-ssh).

- `Open` begins a session on a connection of `ssh`, and its `Handle` works with files. Any number of tasks can use clones
  of it at the same time.
- `Read` and `Write` take a whole file. `Download` and `Upload` copy one between the server and this side, and never
  hold it as a whole.
- `Open` on a handle opens a file, to read and write parts of it with `ReadAt` and `WriteAt`, or to `Resize` it.
- `List` returns the files in a folder, and `Facts` and `LinkFacts` what is known about one: its size, its kind, who may
  do what, and when it was changed.
- `MakeFolder`, `Remove`, `RemoveFolder`, `Rename`, `Replace`, `Link`, `Target`, `Whole`, `SetRights` and `SetTimes` do
  what their names say.

Long files go in many pieces at the same time, so that a server that is far away does not make them slow. A transfer
ends when its task is dropped, and a file is closed when nobody holds it any more. What was written until then stays.

To replace a file so that nobody ever sees a half of it, write to another name in the same folder, then use `Replace`.
It needs OpenSSH or a server that knows its extension `posix-rename`, and fails with `Unknown` on others.

This is version 3 of the protocol, the one that nearly all servers speak. Many of them say no more than "Failure" when
something is in the way, such as a folder that is not empty or a file that exists already. Folders are not copied as a
whole.

## Use

```
dependency sftp ^0.1.0 registry foundation
dependency ssh ^0.1.0 registry foundation
```

```foundation
import sftp
import ssh

// Puts a new version of a site on a server, in one step.
task publish(
    $connection ssh.Handle,
    $page String
) Result<void, sftp.Error> {
    const opening = sftp.Open(connection)
    const opened = $opening.wait()
    const session = opened else reason {
        return .Err(reason)
    }
    const sending = session.Handle.Upload(page, "site/index.new")
    const sent = $sending.wait()
    const size = sent else reason {
        return .Err(reason)
    }
    discard size
    const replacing =
        session.Handle.Replace("site/index.new", "site/index.html")
    const replaced = $replacing.wait()
    const closing = $session.Close()
    $closing.wait()
    replaced
}
```

The tests speak with a small server in memory. The client was also tried with the server of OpenSSH 9.6 and with
`github.com/pkg/sftp` 1.13.7, on files of 200 MB and with transfers that end halfway.

## License

MIT OR Apache-2.0.
