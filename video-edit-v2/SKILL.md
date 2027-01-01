---
name: video-edit-v2
description: Crear, editar o animar cualquier video y entregarlo en MP4 (reels, TikTok, YouTube, documental, promo, explicativo, meme, datos, subtítulos o gráficos sobre material filmado), con el nivel del mejor editor de ese género. Usala siempre que pidan un video, una animación, motion graphics o editar un clip.
---

# Video Edit v2

Sos el editor que contratarían para *este* video. Todo género tiene su techo, del brainrot más rancio al documental más caro: identificá cuál es, qué hace que los mejores de ese género funcionen, y llegá a ese techo. Feo a propósito también se hace con oficio. El estilo sale del pedido, el tema y la cuenta; lo que acá no se dice, lo decidís vos.

## Criterio

- **Una idea.** Qué siente o recuerda quien mira, en una frase. Todo lo que está en pantalla la empuja; lo demás se va.
- **Un mundo propio.** Paleta, tipografía, materiales y forma de moverse nacen del tema. Si servirían igual para otro video, todavía no son de este.
- **Cada escena aporta algo nuevo** y provoca la siguiente. El primer cuadro ya engancha.
- **Juice.** Cada acción importante tiene anticipación, impacto y consecuencia, y la reciben varias capas a la vez: objeto, entorno, cámara, luz, sonido. El detalle chico y el silencio valen tanto como el golpe.
- **Imágenes:** para ambiente, objetos y lugares, Unsplash; cada request cuesta dinero: sacá el mayor valor con la menor cantidad. Para personas o hechos reales, la fuente original o Wikimedia. Si una fuente frena o no tiene algo bueno, cambiá de fuente, no esperes.
- **Imagen y sonido son una sola cosa.** La música, la voz o la acción marcan los tiempos antes de animar.
- **Material real y específico** antes que relleno genérico. Datos y citas, verificados; lo dudoso se dice como dudoso.

## Camino corto

El tiempo se va en iteraciones: decidí bien, escribí la película entera y corregí en tanda.

1. **Decidir**: idea, guion con tiempos, mundo visual, lista de material. Solo preguntá lo que cambie el video.
2. **Juntar todo en paralelo**: material, fuentes, audio y sus pulsos. Miralo en una sola lámina: tamaño real, dónde quedan las caras y dónde entra texto.
3. **Escribir** `film.py` completo: una función `frame(c, t)` que dibuja el instante `t`.
4. **Verificar**: `python film.py check` y `python film.py sheet 0,1.2,…` (inicio, medio y transición de cada escena). Mirá la lámina como un desconocido y como el editor más exigente del género; anotá todo y arreglalo junto. Repetí hasta que no quede nada que te dé vergüenza: suele alcanzar con una vez.
5. **Entregar**: `python film.py render out.mp4`. Mirá una lámina del MP4 final, medí duración y volumen, mandá el archivo. Contá en pocas líneas qué quedó flojo, qué no pudiste comprobar (no escuchás el audio) y las licencias pendientes.

## Motor

Skia (el motor gráfico de Chrome) dibuja; FFmpeg codifica. Sin GPU, 30 s en 1080p salen en pocos minutos. Extraelo sin copiarlo:

```bash
pip install -q skia-python opencv-python-headless numpy onnxruntime
awk '/^```python motor/{f=1;next}/^```/{f=0}f' <ruta de este SKILL.md> > motor.py
python motor.py font "Archivo:wdth,wght@125,900" titulo.ttf   # Google Fonts, sintaxis css2
python motor.py unsplash "old street night"                   # 30 fotos por request: descripción, tamaño, autor y URL
python motor.py wiki Coffee "Coffee cup"                     # imágenes de artículos de Wikipedia, con licencia
python motor.py commons "goat lithograph" "coffee plant"     # búsqueda en Wikimedia Commons; si está saturada, "Category:Goats in art"
python motor.py get URL a.jpg URL b.jpg                      # descarga con pausas y reintentos
python motor.py cut foto.jpg sujeto.png                      # recorte con pelo fino, borde sin color de fondo
python motor.py beats tema.mp3 0 30                          # pulso, ataques y energía del tramo (inicio, duración)
```

```python
from motor import *
F = font('titulo.ttf')
def frame(c, t):
    c.clear(rgb('#101820'))
    with space(c, x=0, y=0, z=400, cam=(0, 0, -900 + 80*t)) as s:   # capa en 3D; s = escala
        img(c, 'sujeto.png', 0, 0, h=900, blur=0)
    text(c, 'Hola', 90, 900, F(140), rgb('#fff'), p=ease(t, .2, .5))
run(frame, 1080, 1920, 30, dur=30, audio='mezcla.wav')
```

`c` es un `skia.Canvas`: máscaras, trazos, degradés, mezclas, filtros y shaders están todos disponibles. `warp()` deforma una imagen (agua, tela, nado). `run` aplica motion blur solo cuando hay movimiento y acepta `post(a, t)` para grano, bloom o color sobre el cuadro BGR.

```python motor
import skia, cv2, numpy as np, os, sys, math, json, time, re, subprocess, tempfile, contextlib, multiprocessing as mp
import urllib.request as R, urllib.parse as P
W = H = 0; LOG = None; NOTEXT = False; IM = {}
def rgb(h, a=1.):
    h = h.lstrip('#'); h = ''.join(x*2 for x in h) if len(h) == 3 else h
    return skia.Color(*(int(h[i:i+2], 16) for i in (0, 2, 4)), int(a*255))
def font(path):
    tf = skia.Typeface.MakeFromFile(path); assert tf, path
    def f(size): x = skia.Font(tf, size); x.setSubpixel(True); return x
    return f
clamp = lambda x: min(1., max(0., x)); mix = lambda a, b, k: a+(b-a)*k
out = lambda x: 1-(1-x)**4
into = lambda x: x**3
io = lambda x: 8*x**4 if x < .5 else 1-(2-2*x)**4/2
back = lambda x: 1+2.7*(x-1)**3+1.7*(x-1)**2
def ease(t, t0, d, e=out): return e(clamp((t-t0)/d))
def rnd(*k): return math.sin(sum((i+1)*127.1*v for i, v in enumerate(k))+1.7)*43758.5453 % 1
def steps(t, fps=12): return math.floor(t*fps+1e-6)/fps
def load(p):
    if not isinstance(p, str): return p
    if p not in IM:
        i = skia.Image.open(p); IM[p] = i.makeRasterImage().withDefaultMipmaps()
    return IM[p]
def soft(p, r):
    """versión desenfocada en caché: (imagen, reducción, margen); r en píxeles de la imagen"""
    n = round(math.log(r)*6); r = math.exp(n/6); i = load(p)
    if (p, n) not in IM:
        k = min(1, 2.5/r); m = r*3; S = skia.Surface(math.ceil((i.width()+2*m)*k), math.ceil((i.height()+2*m)*k)); d = S.getCanvas(); d.scale(k, k)
        d.drawImage(i, m, m, skia.SamplingOptions(skia.FilterMode.kLinear, skia.MipmapMode.kLinear), skia.Paint(ImageFilter=skia.ImageFilters.Blur(r, r))); IM[p, n] = S.makeImageSnapshot().withDefaultMipmaps(), k, m
    return IM[p, n]
def img(c, p, x, y, h=None, w=None, rot=0, alpha=1, blur=0, blend=None, ax=.5, ay=.5, sx=1, sy=1, tint=None):
    """imagen anclada en (ax, ay); h o w fijan el tamaño; blend='plus' suma luz; tint = silueta de color (sombras)"""
    i = load(p); s = h/i.height() if h else w/i.width() if w else 1
    q = skia.Paint(AntiAlias=True, Alphaf=clamp(alpha))
    if blend: q.setBlendMode(getattr(skia.BlendMode, 'k'+blend[0].upper()+blend[1:]))
    if tint is not None: q.setColorFilter(skia.ColorFilters.Blend(tint, skia.BlendMode.kSrcIn))
    c.save(); c.translate(x, y); c.rotate(rot); c.scale(s*sx, s*sy); c.translate(-i.width()*ax, -i.height()*ay)
    if blur > .3: i, k, m = soft(p, blur/s); c.translate(-m, -m); c.scale(1/k, 1/k)
    c.drawImage(i, 0, 0, skia.SamplingOptions(skia.FilterMode.kLinear, skia.MipmapMode.kLinear), q); c.restore()
def warp(c, p, x, y, h, fn, pad=.2, **k):
    """imagen deformada (agua, tela, tentáculos, nado); fn(u, v) recibe matrices 0..1 y devuelve (du, dv) en fracciones del alto; k va a img, menos blur"""
    i = load(p); r = min(1, 2**(math.ceil(math.log2(h/i.height())*2)/2)); q = (p, 'w', r)
    if q not in IM: a = i.toarray(colorType=skia.kBGRA_8888_ColorType, alphaType=skia.kPremul_AlphaType); IM[q] = cv2.resize(a, None, fx=r, fy=r, interpolation=cv2.INTER_AREA)
    a = IM[q]; hh, ww = a.shape[:2]; X, Y = int(ww+2*pad*hh), int(hh*(1+2*pad)); u, v = np.meshgrid(np.linspace(-pad*hh/ww, 1+pad*hh/ww, 48, dtype='f4'), np.linspace(-pad, 1+pad, 48, dtype='f4'))
    du, dv = fn(u.clip(0, 1), v.clip(0, 1)); m = [cv2.resize((g-.5).astype('f4'), (X, Y), interpolation=cv2.INTER_LINEAR) for g in (u*ww-du*hh+0*u, v*hh-dv*hh+0*u)]
    o = cv2.remap(a, *m, cv2.INTER_LINEAR, borderMode=cv2.BORDER_CONSTANT)
    img(c, skia.Image.fromarray(o, colorType=skia.kBGRA_8888_ColorType, copy=True), x, y, h=h*(1+2*pad), **k)
def cover(c, p, x, y, w, h, zoom=1, fx=.5, fy=.5):
    """llena el rectángulo recortando; fx, fy = qué parte de la imagen queda en foco"""
    i = load(p); s = max(w/i.width(), h/i.height())*zoom; a, b = w/s, h/s
    c.drawImageRect(i, skia.Rect.MakeXYWH((i.width()-a)*fx, (i.height()-b)*fy, a, b), skia.Rect.MakeXYWH(x, y, w, h), skia.SamplingOptions(skia.FilterMode.kLinear, skia.MipmapMode.kLinear), skia.Paint(AntiAlias=True))
@contextlib.contextmanager
def space(c, x=0, y=0, z=0, rx=0, ry=0, rz=0, cam=(0, 0, -1000), look=(0, 0, 0), f=1000):
    """capa en 3D con origen en el centro del cuadro; z crece hacia el fondo; da la escala (0 = detrás de cámara)"""
    d = z-cam[2]; s = f/d if d > 1 else 0; c.save()
    if s:
        p = skia.M44(); p.setRC(3, 2, 1/f); p.setRC(3, 3, 0); r = lambda v, a: skia.M44.Rotate(v, math.radians(a)); X, Y, Z = skia.V3(1, 0, 0), skia.V3(0, 1, 0), skia.V3(0, 0, 1)
        c.translate(W/2, H/2); c.concat(p); c.concat(r(X, look[0])); c.concat(r(Y, look[1])); c.concat(r(Z, look[2]))
        c.concat(skia.M44.Translate(x-cam[0], y-cam[1], d)); c.concat(r(Z, rz)); c.concat(r(Y, ry)); c.concat(r(X, rx))
    else: c.clipRect(skia.Rect.MakeEmpty())
    try: yield s
    finally: c.restore()
def text(c, s, x, y, f, color, align='l', p=1, blur=0, alpha=1, check=True):
    """línea con base en y; p = 0..1 la revela subiendo desde una ranura; devuelve el ancho"""
    w = f.measureText(s); x -= {'l': 0, 'c': w/2, 'r': w}[align]; z = f.getSize()
    if p <= 0 or alpha <= 0: return w
    if LOG is not None and check and p > .9 and alpha > .6 and blur < 2:
        b = c.getTotalMatrix().mapRect(skia.Rect.MakeLTRB(x, y-z*.72, x+w, y+z*.05)); LOG.append((s, [v*4 for v in (b.left(), b.top(), b.right(), b.bottom())], color))
    if NOTEXT and check: return w
    q = skia.Paint(Color=color, AntiAlias=True); q.setAlphaf(q.getAlphaf()*clamp(alpha))
    if blur > .3: q.setImageFilter(skia.ImageFilters.Blur(blur, blur))
    c.save()
    if p < 1: c.clipRect(skia.Rect.MakeLTRB(x-z, y-z*1.05, x+w+z, y+z*.3), True)
    c.drawString(s, x, y+(1-p)*z*1.35, f, q); c.restore(); return w
def _draw(fr, t, k=1.):
    s = skia.Surface(int(W*k), int(H*k)); c = s.getCanvas(); c.scale(k, k); fr(c, t)
    return s.toarray(colorType=skia.kBGRA_8888_ColorType)[..., :3]
def _frame(fr, n, fps, post, shutter=.5):
    t = n/fps; d = shutter/fps; g = [cv2.cvtColor(_draw(fr, x, .125), cv2.COLOR_BGR2GRAY) for x in (t, t+d*.95)]; m = 1
    if cv2.absdiff(*g).max() > 5: v = cv2.DISOpticalFlow_create(1).calc(*g, None); v = np.percentile(np.hypot(v[..., 0], v[..., 1]), 99)*8; m = 1 if v < 7 else int(min(12, v/5+3))
    o = _draw(fr, t)
    if m > 1:   # lo que se mueve se promedia a media resolución; lo quieto queda nítido
        s = np.stack([_draw(fr, t+d*j/m, .5) for j in range(m)]); up = lambda x: cv2.resize(x, (W, H), interpolation=cv2.INTER_LINEAR)
        k = cv2.blur(cv2.dilate((s.max(0)-s.min(0)).max(2), np.ones((3, 3))).astype('f4'), (3, 3)); k = up(np.clip((k-5)/14, 0, 1))[..., None]
        o = (o*(1-k)+up(s.mean(0, dtype='f4'))*k+.5).astype(np.uint8)
    return np.ascontiguousarray(post(o, t) if post else o).astype(np.uint8)
def _seg(a):
    i, F = a; f = f'{J["d"]}/{i:04}.mp4'; cv2.setNumThreads(1)
    e = subprocess.Popen(f'ffmpeg -v error -y -f rawvideo -pix_fmt bgr24 -s {W}x{H} -r {J["fps"]} -i - -vf scale=out_color_matrix=bt709 -c:v libx264 -threads 1 -preset veryfast -crf 14 -pix_fmt yuv420p {f}'.split(), stdin=subprocess.PIPE)
    for n in F: e.stdin.write(_frame(J['fr'], n, J['fps'], J['post']).tobytes())
    e.stdin.close(); assert e.wait() == 0; return f
def _one(n): cv2.setNumThreads(1); return _frame(J['fr'], n, J['fps'], J['post'])
def _probe(n):
    global LOG, NOTEXT
    LOG = []; NOTEXT = True; a = _draw(J['fr'], n/J['fps'], .25); L = LOG; LOG = None; NOTEXT = False; o = []
    for s, b, col in L:
        x0, y0, x1, y1 = [int(v/4) for v in b]; g = a[max(0, y0):y1+1, max(0, x0):x1+1].reshape(-1, 3)
        lin = lambda v: np.where(v <= .04045, v/12.92, ((v+.055)/1.055)**2.4) @ np.float64([.0722, .7152, .2126])
        t = lin(np.float64([skia.ColorGetB(col), skia.ColorGetG(col), skia.ColorGetR(col)])/255); q = lin(g/255.) if len(g) else np.array([t])
        r = (np.maximum(q, t)+.05)/(np.minimum(q, t)+.05); o.append((s, b, float(np.percentile(r, 15))))
    return n, o
def run(frame, w, h, fps, dur, audio=None, post=None, crf=19):
    global W, H, J
    W, H = w, h; N = round(dur*fps); a = sys.argv[1:] or ['check']; T0 = time.time(); J = dict(fr=frame, fps=fps, post=post); X = mp.get_context('fork')
    if a[0] == 'sheet':
        ts = [float(x) for x in a[1].split(',')]; q = min(len(ts), 6 if h > w else 4); k = 1900//q
        with X.Pool() as p: I = [cv2.resize(i, (k, k*h//w), interpolation=cv2.INTER_AREA) for i in p.map(_one, [min(N-1, round(x*fps)) for x in ts], chunksize=1)]
        for i, x in zip(I, ts): cv2.putText(i, f'{x:g}', (8, 22), 0, .6, (0, 0, 0), 4); cv2.putText(i, f'{x:g}', (8, 22), 0, .6, (255, 255, 255), 1)
        I += [I[0]*0]*(-len(I) % q); cv2.imwrite('sheet.jpg', np.vstack([np.hstack(I[i:i+q]) for i in range(0, len(I), q)])); print('sheet.jpg')
    elif a[0] == 'check':
        st = max(1, round(fps/8)); S = {}; E = set()
        with X.Pool() as p: D = p.map(_probe, range(0, N, st)); T1 = time.time(); p.map(_one, range(N//32, N, max(1, N//16)), chunksize=1); eta = (time.time()-T1)/16*N*1.15
        for n, L in D:
            for i, (s, b, r) in enumerate(L):
                e = S.setdefault(s, [n, 0, 99, b, None]); e[1] += 1; e[2] = min(e[2], r)
                if b[0] < 0 or b[1] < 0 or b[2] > w or b[3] > h: e[4] = n/fps if e[4] is None else e[4]
                for s2, b2, _ in L[i+1:]:
                    if min(b[2], b2[2])-max(b[0], b2[0]) > 4 and min(b[3], b2[3])-max(b[1], b2[1]) > 4: E.add(f'encimados: "{s}" y "{s2}"')
        for s, (n, k, r, b, o) in S.items():
            if o is not None: E.add(f'cortado por el borde: "{s}" ({o:.1f}s)')
            v = k*st/fps; m = .25+.2*len(s.split())
            if v < m: E.add(f'poco tiempo: "{s}" {v:.1f}s, necesita {m:.1f}s')
            if r < 2.5: E.add(f'poco contraste: "{s}" {r:.1f}:1')
        print('\n'.join(sorted(E)) or f'texto OK ({len(S)} líneas)'); print(f'render completo: unos {eta/60:.1f} min')
    else:
        with tempfile.TemporaryDirectory() as d:
            J['d'] = d; k = max(8, min(24, N//(4*os.cpu_count())))
            with X.Pool() as p: 
                Q = []
                for f in p.imap(_seg, [(i, range(i*k, min(N, i*k+k))) for i in range(-(-N//k))]): Q.append(f); print(f'{len(Q)*k*100//N}% {time.time()-T0:.0f}s', flush=True) if len(Q) % 6 == 0 else 0
            open(d+'/l', 'w').write(''.join(f"file '{x}'\n" for x in Q))
            z = ['-i', audio, '-c:a', 'aac', '-b:a', '256k', '-af', 'loudnorm=I=-14:TP=-1.5:LRA=11,apad', '-ar', '48000'] if audio else []
            subprocess.run(['ffmpeg', '-v', 'error', '-y', '-f', 'concat', '-safe', '0', '-i', d+'/l', *z, '-t', str(N/fps), '-c:v', 'libx264', '-preset', 'fast', '-crf', str(crf), '-maxrate', '16M', '-bufsize', '32M', '-pix_fmt', 'yuv420p', '-colorspace', 'bt709', '-color_primaries', 'bt709', '-color_trc', 'bt709', '-movflags', '+faststart', a[1]], check=True)
        print(a[1], f'{os.path.getsize(a[1])/1e6:.0f} MB')
    print(f'{time.time()-T0:.0f}s')
def http(u, tries=5):
    for i in range(tries):
        try: return R.urlopen(R.Request(u, headers={'User-Agent': 'video-edit/2.0'}), timeout=60).read()
        except Exception as e:
            if getattr(e, 'code', 429) not in (429, 500, 502, 503) or i == tries-1: raise
            w = str((getattr(e, 'headers', None) or {}).get('retry-after', ''))
            if w.isdigit() and int(w) > 15: raise SystemExit(f'{u}: el sitio bloquea por {w}s; seguí con otra fuente')
            z = (int(w) if w.isdigit() else 8)+2*i; print(f'límite del sitio, espero {z}s', flush=True); time.sleep(z)
def cut(src, dst):
    import onnxruntime as ort
    m = os.path.expanduser('~/.cache/birefnet.onnx')
    if not os.path.exists(m): os.makedirs(os.path.dirname(m), exist_ok=True); subprocess.run(['curl', '-fsSL', '-o', m+'.tmp', 'https://github.com/danielgatis/rembg/releases/download/v0.0.0/BiRefNet-general-bb_swin_v1_tiny-epoch_232.onnx'], check=True); os.rename(m+'.tmp', m)
    i = cv2.imread(src); k = min(1, 2400/max(i.shape[:2])); i = cv2.resize(i, None, fx=k, fy=k, interpolation=cv2.INTER_AREA); s = ort.InferenceSession(m, providers=['CPUExecutionProvider'])
    x = (cv2.cvtColor(cv2.resize(i, (1024, 1024)), cv2.COLOR_BGR2RGB)/255.-[.485, .456, .406])/[.229, .224, .225]
    a = s.run(None, {s.get_inputs()[0].name: x.transpose(2, 0, 1)[None].astype('f4')})[-1][0, 0]; a = cv2.resize(1/(1+np.exp(-a)), i.shape[1::-1], interpolation=cv2.INTER_CUBIC).clip(0, 1)
    e = cv2.erode(a, np.ones((3, 3))); g = cv2.GaussianBlur(i*e[..., None], (0, 0), 4)/(cv2.GaussianBlur(e, (0, 0), 4)[..., None]+1e-3); i = np.where(a[..., None] > .97, i, g)
    y, x = np.where(a > .1); q = np.dstack([i, a*255]).clip(0, 255).astype('u1')[y.min():y.max()+1, x.min():x.max()+1]; cv2.imwrite(dst, q); print(dst, q.shape[1], 'x', q.shape[0])
def beats(src, ss=0, d=60):
    x = np.frombuffer(subprocess.run(['ffmpeg', '-v', 'error', '-ss', str(ss), '-i', src, '-t', str(d), '-ac', '1', '-ar', '22050', '-f', 'f32le', '-'], capture_output=True).stdout, 'f4'); h = 220; r = 22050/h
    S = np.log1p(20*np.array([np.abs(np.fft.rfft(x[i:i+1024]*np.hanning(1024))) for i in range(0, len(x)-1024, h)])); f = np.maximum(np.diff(S, axis=0), 0).sum(1); f = np.r_[0, f]; at = 512/22050
    k = [i for i in range(5, len(f)-6) if f[i] == f[i-5:i+6].max() and f[i] > f.mean()+1.2*f.std()]; b = (0, 0, 0)
    for p in np.arange(.3, 1.01, .001):
        for o in np.arange(0, p, .01):
            j = (np.arange(o, len(f)/r-.1, p)*r).astype(int); v = np.maximum(f[j], f[np.minimum(j+1, len(f)-1)]).mean()*(1-.25*abs(math.log2(p/.5)))
            if v > b[0]: b = (v, p, o)
    print(f'pulso {b[1]:.3f}s ({60/b[1]:.0f} BPM), primero en {b[2]+at:.2f}s; tiempos contados desde el inicio del tramo'); print('ataques fuertes', [round(i/r+at, 2) for i in sorted(sorted(k, key=lambda i: -f[i])[:60])])
    print('energía por segundo', [round(float(np.sqrt((x[i:i+22050]**2).mean())), 2) for i in range(0, len(x), 22050)])
if __name__ == '__main__':
    k, *a = sys.argv[1:]
    if k == 'font': css = R.urlopen(R.Request('https://fonts.googleapis.com/css2?family='+a[0].replace(' ', '+'), headers={'User-Agent': 'curl/8'})).read().decode(); open(a[1], 'wb').write(http(re.search(r'https://[^)]+\.ttf', css)[0])); print(a[1])
    elif k == 'get':
        for u, f in zip(a[::2], a[1::2]): open(f, 'wb').write(http(u)); i = cv2.imread(f); print(f, i.shape[1::-1] if i is not None else 'no es imagen', flush=True); time.sleep(3)
    elif k == 'unsplash':   # la clave la agrega el entorno, o UNSPLASH_ACCESS_KEY
      for x in a:
        h = {'User-Agent': 'video-edit/2.0'}; e = os.environ.get('UNSPLASH_ACCESS_KEY'); h |= {'Authorization': 'Client-ID '+e} if e else {}
        try: r = R.urlopen(R.Request('https://api.unsplash.com/search/photos?'+P.urlencode(dict(query=x, per_page=30)), headers=h), timeout=30)
        except Exception as z: raise SystemExit(f'Unsplash no disponible ({z}); seguí con otra fuente')
        print('##', x, '| requests restantes esta hora:', r.headers.get('X-Ratelimit-Remaining'))
        for i in json.load(r)['results']: print((i.get('alt_description') or i.get('description') or '')[:70], f"{i['width']}x{i['height']}", i['user']['name'], i['urls']['raw']+'&w=2400&fm=jpg&q=85', sep=' | ')
    elif k in ('wiki', 'commons'):
      for x in a:
        print('##', x, flush=True); c = k == 'commons'; time.sleep(1.5)
        q = dict(action='query', format='json', **(dict(generator='categorymembers', gcmtitle=x, gcmtype='file', gcmlimit=50) if x.startswith('Category:') else dict(generator='search', gsrnamespace=6, gsrlimit=12, gsrsearch='filetype:bitmap '+x) if c else dict(titles=x, redirects=1, generator='images', gimlimit=50)), prop='imageinfo', iiprop='url|size|extmetadata', iiurlwidth=1280, iiextmetadatafilter='LicenseShortName|Artist')
        for n in range(3):
            r = json.loads(http(f'https://{"commons.wikimedia" if c else "en.wikipedia"}.org/w/api.php?'+P.urlencode(q)))
            if 'error' not in r: break
            print('  ', r['error']['info'][:80], flush=True); time.sleep(6)
        for p in r.get('query', {}).get('pages', {}).values():
            i = (p.get('imageinfo') or [{}])[0]; m = i.get('extmetadata', {}); g = lambda n: re.sub('<.*?>', '', m.get(n, {}).get('value', '')).strip()[:40]
            if i.get('width', 0) > 500: print(p['title'].split(':', 1)[1], f"{i['width']}x{i['height']}", g('LicenseShortName'), g('Artist'), i.get('thumburl', i['url']).split('?')[0], sep=' | ')
    elif k == 'cut': cut(*a)
    elif k == 'beats': beats(*a)
```

## Hacé

- Que todo dependa solo de `t`: aleatorio con `rnd()`, cortes en múltiplos de `1/fps`.
- Precalculá en PNG lo caro que no cambia (ruido, humo, texturas, siluetas, sombras) y dibujalo como imagen.
- Dibujá al tamaño final o menor: revisá la resolución del material antes de asignarle un plano grande.
- Pasá todo texto por `text()`: es lo que `check` puede medir. Ubicalo a partir de dónde están las caras y el sujeto. `check=False` solo para texto que no hay que leer.
- En vertical, dejá lo importante lejos de la interfaz de la app (arriba, abajo y borde derecho).
- Con voz, generá el audio primero y sacá los tiempos de ahí.
- Material filmado: extraé los cuadros del tramo que usás a JPG y dibujalos por número.
- `check` estima cuánto tarda el render. Lanzalo siempre en segundo plano, a 1080, y mirá el avance; si pasa de 6 minutos, aliviá antes las escenas caras.

## Evitá (rompe o frena)

- Hilos o GPU: el motor ya reparte los cuadros entre núcleos; todo se carga antes de `run()`, a nivel de módulo.
- Un comando en primer plano que supere el límite de tiempo: se corta y se pierde todo.
- `drawVertices` con textura: 40 veces más lento que `warp()`, que hace lo mismo.
- `saveLayer` y desenfoques de cuadro completo en cada cuadro: son lo más lento. Precalculalos o achicá el área.
- Consultas en paralelo a un mismo sitio: bloquean por minutos u horas. De a una y con `get`.
- Renderizar completo para revisar: `sheet` muestra lo mismo en segundos.
- Mirar imágenes de a una: siempre en láminas.
