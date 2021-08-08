## Fennel

```lua
require("moonwalk").add_loader("fnl", function(src)
    return require("fennel").compileString(src)
end)
```

## Teal

```lua
require("moonwalk").add_loader("tl", function(src)
    local tl = require("tl")
    local errs = {}
    local _, program = tl.parse_program(tl.lex(src), errs)
    if #errs > 0 then
        error(errs[1].y .. ":" .. errs[1].x .. ": " .. errs[1].msg, 0)
    end
    return tl.pretty_print_ast(program)
end)
```