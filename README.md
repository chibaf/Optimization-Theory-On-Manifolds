# Optimization-Theory-On-Manifolds

## on julia
using Manopt, Manifolds, Random, LinearAlgebra, ManifoldDiff  
using ManifoldDiff: grad_distance, prox_distance  
Random.seed!(42);  

## references
多様体上の最適化理論 | オーム社  2024  
https://www.ohmsha.co.jp/book/9784274231186.html

Home · Manopt.jl  
https://manoptjl.org/stable/

HiroyukiSatoLab/manifold-optimization-book: 『多様体上の最適化理論』サポートページ  
https://github.com/HiroyukiSatoLab/manifold-optimization-book

MATLAB to Julia translator | MATLAB to Julia converter  
https://lakras.github.io/matlab-to-julia/
