# Example sessions

These are abbreviated. In a real session, wait for the user's explanation
before auditing it.

## Example 1: jargon hiding a gap

**User:** Check my understanding of HTTPS.

**Agent:** Explain HTTPS from memory, in plain language, as if teaching a
smart beginner. Define any term you keep.

**User:** HTTPS is HTTP with TLS. TLS encrypts the traffic so nobody can
read it. The server has a certificate, and the browser checks it. Then they
do a handshake and use symmetric encryption.

**Agent:**

**Concept:** HTTPS

**What landed**
- HTTPS is HTTP carried over an encrypted channel
- The browser checks something about the server before trusting it
- After setup, the two sides use a shared key for the actual data

**Gaps**
- "TLS encrypts the traffic" — this names the tool. It does not say what
  problem the handshake solves.
- "the browser checks it" — checks what, against what, and what happens if
  the check fails?
- "symmetric encryption" — you used the term, then stopped. Why switch to
  it after the handshake?

**Beginner questions**
1. If the traffic is encrypted, what could an attacker still do without the
   certificate check?
2. Why not use the certificate keys for every later message?
3. What does the browser already trust before this connection starts?

Rewrite the explanation in plain language. Cover the gaps. Keep it short.

## Example 2: analogy with no mapping

**User:** Let me explain gradient descent.

**Agent:** Explain gradient descent from memory, in plain language. One
concept. Define any term you keep.

**User:** It's like walking downhill in fog. You feel the slope and take a
step down. Eventually you reach the bottom.

**Agent:**

**Concept:** Gradient descent

**What landed**
- The method uses local slope, not a full map of the landscape
- It moves in steps toward lower values

**Gaps**
- "walking downhill in fog" — you never said what the hill, the position,
  or the height *are* in the actual problem.
- "take a step down" — how big is the step, and what decides the direction?
- "the bottom" — bottom of what quantity?

**Beginner questions**
1. In a model, what plays the role of your position on the hill?
2. What number is the "height"?
3. What goes wrong if the step is huge?

Rewrite the explanation in plain language. Cover the gaps. Keep it short.

## Example 3: not a teach-back

**User:** What is a mutex?

**Agent:** Answer the question normally. Do not start a Feynman session
unless the user then asks to check their understanding.

## Example 4: prerequisite only named

**User:** Check my understanding of backpropagation. Assume I know what a
neural net is, but check the calculus if I lean on it.

**Agent:** I'll play a beginner who knows what a neural net is, but not
backpropagation. Explain it from memory, in plain language. If you use
calculus, be ready to say what that step is doing.

**User:** You run the input forward, compute the loss, then apply the chain
rule backward to get the gradients, then update the weights.

**Agent:**

**Concept:** Backpropagation
**Audience:** knows what a neural net is; calculus is not assumed

**What landed**
- There is a forward pass that produces a loss
- Learning uses those later numbers to change the weights

**Gaps**
- "apply the chain rule backward" — this names a tool. It does not say
  what is being differentiated, or why the pass goes backward.
- "get the gradients" — gradient of what, with respect to what?

The hole is the chain rule, not the rest of backprop. Explain the chain
rule in plain language, with one tiny numeric example. Then we will return
to backpropagation.

## Example 5: math needs the steps

**User:** Let me explain why a quadratic \(ax^2 + bx + c\) has vertex at
\(x = -b/2a\).

**Agent:** I'll assume algebra, not calculus. First say in plain language
what the vertex is. Then show the work: derive \(x = -b/2a\), or complete
the square on a tiny example such as \(x^2 - 4x + 1\).

**User:** You take the derivative, set it to zero, and solve. That's the
vertex.

**Agent:**

**Concept:** Vertex of a quadratic
**Audience:** algebra assumed; calculus not assumed

**What landed**
- The vertex is a special x-value of the parabola
- Setting a derivative to zero is one way to find it

**Gaps**
- "take the derivative" — calculus was not assumed, and the steps are
  missing.
- "that's the vertex" — you have not shown why that x-value is the
  highest or lowest point.

Show the work on \(x^2 - 4x + 1\). Write each algebra step. Then say in
plain language why that point is the bottom of the curve.
