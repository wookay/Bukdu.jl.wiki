```
module Bukdu.Deps.Json

using JSON

function decode(::IOBuffer)
end

function decode(::AbstractString)
end

function encode(::Any)::String
end

end
```