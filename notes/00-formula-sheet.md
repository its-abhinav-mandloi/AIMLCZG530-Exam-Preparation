# AIMLCZG530 Formula Sheet

Draft this by hand from memory before using it for correction.

## Vector Semantics

- Log TF: `tf(t,d) = 1 + log10(count(t,d))` for a nonzero count
- IDF: `idf(t) = log10(N / df(t))`
- TF-IDF: `w(t,d) = tf(t,d) * idf(t)`
- Cosine: `cos(a,b) = (a dot b) / (||a||_2 ||b||_2)`

## Word2Vec / SGNS

- Sigmoid: `sigma(x) = 1 / (1 + exp(-x))`
- Pair probability: `P(t=1|w,c) = sigma(v_w dot u_c)`
- Error factor: `sigma(v_w dot u_c) - t`
- Gradient descent: `theta_new = theta_old - eta * grad_theta L`
- Analogy: `v_b* ~= v_a* - v_a + v_b`

## N-Gram Language Models

- Chain rule: `P(w_1...w_N) = product_i P(w_i | w_1...w_(i-1))`
- MLE: `P(w|h) = C(h,w) / C(h)`
- Add-k: `P_k(w|h) = (C(h,w)+k) / (C(h)+kV)`
- Interpolation: `P_hat = sum_i lambda_i P_i`, where `sum_i lambda_i = 1`
- Perplexity: `PP(W) = P(W)^(-1/N)`
- Stable log form: `PP(W) = exp(-(1/N) sum_i ln P(w_i|h_i))`

## Neural Networks

- Linear step: `z = Wx + b`
- ReLU: `max(0,z)`
- Softmax: `softmax(z_i) = exp(z_i) / sum_j exp(z_j)`
- One-hot cross-entropy: `L = -ln(p_true)`
- Update: `W_new = W_old - eta * dL/dW`
- Feed-forward LM parameters:
  `Vd + ((nd)H + H) + (HV + V)`

## HMM And Decoding

- Transition: `a_ij = P(t_j | t_i)`
- Emission: `b_j(w) = P(w | t_j)`
- Joint score: `P(t_1) b_(t_1)(w_1) product_(i=2..N)
  a_(t_(i-1),t_i) b_(t_i)(w_i)`
- Forward:
  `alpha_t(j) = b_j(w_t) sum_i alpha_(t-1)(i) a_ij`
- Viterbi:
  `delta_t(j) = b_j(w_t) max_i delta_(t-1)(i) a_ij`
- Viterbi time: `O(T S^2)` for `T` tokens and `S` states
