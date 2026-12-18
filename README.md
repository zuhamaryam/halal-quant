<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=6B0F2B&height=130&section=header&text=Halal%20Quant&fontSize=38&fontColor=ffffff&animation=fadeIn"/>
<p align="center"><b>Interest-Free, Shariah-Screened Portfolio System</b><br>Bayesian Shrinkage • Regime Filtering • Accelerated Gradient Optimisation</p>
<p align="center"><img src="https://img.shields.io/badge/Python-6B0F2B?style=for-the-badge&logo=python&logoColor=white"/><img src="https://img.shields.io/badge/Monte%20Carlo-50%20Worlds-6B0F2B?style=for-the-badge"/><img src="https://img.shields.io/badge/Sharpe-%2B0.09-6B0F2B?style=for-the-badge"/></p>

## Overview
Long-only, unlevered portfolio system for investors who cannot use interest, leverage, or short selling. It combines Shariah screening, Bayesian factor shrinkage, HMM regime filtering, Ledoit-Wolf risk estimation, and accelerated projected-gradient optimisation.

## Flow
```mermaid
flowchart LR
A[Market Data] --> B[Shariah Screening] --> C[Signals: Momentum + Quality]
C --> D[Bayesian Shrinkage] --> E[HMM Regime Filter] --> F[Ledoit-Wolf Risk]
F --> G[Projected Gradient Optimiser] --> H[Backtest + Monte Carlo]
