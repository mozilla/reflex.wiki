This general overview of the reflex library function APIs:

```
Stream changes
Object options
Mutable readable

function Writer(update, open, close) {
    return write
}

function update(readable, change) {
    update readable
}

function open(options) {
    return create readable
}

function close(readable, options) {
    destruct readable
}

function Component(read, write) {
    return react
}

function read(readable) {
    return input
}

function write(changesStream, options) {
    return readable
}

function react(changesStream, options) {
    return input
}

function Unit(
    mapping<query, react>
) {
    return react
}

function Overlay(mapping<query, func<prev, current>) {
    return fork
}

function fork(changes) {
    return changes
}

```