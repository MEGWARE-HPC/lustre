Patches applied to the server kernel SRPM by `megware/build/build-kernel.sh`,
in name order, as `NNNN-<subject>.patch` for `git apply -p1`.

None at the moment: the jbd2 checkpoint shrinker fix that lived here is in
Whamcloud's own 9.8 kernel since LU-21409 (lustre-master build 4784), so the
kernel is rebuilt unchanged under the megware release tag.
