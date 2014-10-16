# [(_glCoreTextureReset t)](../blob/master/modules/ln_glcore/glcore.scm)
_glCoreTextureReset resets/clears a texture

|Parameter | Description |
|:--------:|-------------|
| t | Texture to be cleared |

### Example
Example 1: As used in [(glCoreTextureReset)](glCoreTextureReset) in a loop that clears all textures:

    (define (glCoreTextureReset)
      (let ((tlist '()))
         (table-for-each (lambda (k v) (set! tlist (append tlist (list k)))) glCore:textures)
         (let loop ((ts tlist))
            (if (fx> (length ts) 0) (begin
            (_glCoreTextureReset (car ts))
            (loop (cdr ts)))))))
