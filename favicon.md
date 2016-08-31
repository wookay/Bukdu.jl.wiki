```
Dubhe	α UMa	1.8	124
Merak	β UMa	2.4	79
Phecda	γ UMa	2.4	84
Megrez	δ UMa	3.3	58
Alioth	ε UMa	1.8	81
Mizar	ζ UMa	2.1	78
Alkaid	η UMa	1.9	101
```

```julia
julia> f(x) = log(6-x)^2

julia> f(3.3)
0.9865490845880717

julia> f(1.8)
2.0594675947248806

julia> f(2.4)
1.640791516450232

julia> f(3.3)
0.9865490845880717

julia> f(1.8)
2.0594675947248806

julia> f(2.1)
1.8522571781848602

julia> f(1.9)
1.9908842399800437
```