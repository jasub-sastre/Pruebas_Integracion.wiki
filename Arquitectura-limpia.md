# Arquitectura limpia del proyecto

El proyecto sigue una separación por capas inspirada en arquitectura limpia: el dominio no depende de frameworks ni de infraestructura, y las
dependencias siempre apuntan **hacia adentro**, es decir, la idea es que funcione lógicamente aún sin haber montado la infraestructura que se montaría en un caso real.