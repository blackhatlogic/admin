<?php
/**
 * WP Admin Maker — Dark UI (Folder-only input + Copy fix)
 * Gunakan HANYA di situs yang kamu miliki/diizinkan. Simpan privat.
 */

declare(strict_types=1);
session_start();
header('Content-Type: text/html; charset=utf-8');
header('X-Robots-Tag: noindex, nofollow');
ini_set('display_errors', '0');

if (!isset($_SESSION['csrf'])) {
    $_SESSION['csrf'] = bin2hex(random_bytes(16));
}
function h(string $s): string { return htmlspecialchars($s, ENT_QUOTES, 'UTF-8'); }

/** Password acak kuat */
function generateStrongPassword(int $length = 18): string {
    $sets = [
        'abcdefghjkmnpqrstuvwxyz',
        'ABCDEFGHJKMNPQRSTUVWXYZ',
        '23456789',
        '!@#$%^&*()_+-=[]{}|;:,.<>?'
    ];
    $password = '';
    foreach ($sets as $set) $password .= $set[random_int(0, strlen($set) - 1)];
    $all = implode('', $sets);
    for ($i = strlen($password); $i < $length; $i++) $password .= $all[random_int(0, strlen($all) - 1)];
    return str_shuffle($password);
}

/** Cari root WP (cari wp-load.php) dari folder start, naik max 3 tingkat */
function locateWpRoot(string $startDir): ?string {
    $path = rtrim($startDir, "/\\");
    for ($i = 0; $i < 4; $i++) {
        if (is_file($path . DIRECTORY_SEPARATOR . 'wp-load.php')) return $path;
        $parent = dirname($path);
        if ($parent === $path) break;
        $path = $parent;
    }
    return null;
}

$errors = [];
$success = null;

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!hash_equals($_SESSION['csrf'], $_POST['csrf'] ?? '')) {
        $errors[] = 'Sesi tidak valid (CSRF). Muat ulang halaman.';
    } else {
        $wp_root_in = trim((string)($_POST['wp_root'] ?? '')); // Folder WP saja
        $username   = trim((string)($_POST['username'] ?? 'superadmin'));
        $email      = trim((string)($_POST['email'] ?? 'coimai@example.com'));

        if ($wp_root_in === '') {
            $errors[] = 'Path folder WordPress wajib diisi.';
        } else {
            $candidate = $wp_root_in;

            // Jika user salah isi file (mis. .../wp-config.php), paksa ambil direktori-nya
            if (is_file($candidate)) $candidate = dirname($candidate);

            $resolved = realpath($candidate) ?: $candidate;
            if (!is_dir($resolved)) {
                $errors[] = 'Folder tidak ditemukan: ' . h($resolved);
            } else {
                $wp_root = locateWpRoot($resolved);
                if (!$wp_root) {
                    $errors[] = 'Folder tidak berisi instalasi WordPress (wp-load.php tidak ditemukan).';
                } else {
                    $wp_load = $wp_root . DIRECTORY_SEPARATOR . 'wp-load.php';
                    require_once $wp_load;                          // WP akan menemukan wp-config.php sendiri
                    require_once ABSPATH . 'wp-includes/pluggable.php';

                    if ($username === '') $username = 'superadmin';
                    if ($email === '')    $email    = 'coimai@example.com';

                    if (function_exists('username_exists') && username_exists($username)) {
                        $errors[] = "Username '" . h($username) . "' sudah terdaftar.";
                    }
                    if (function_exists('email_exists') && email_exists($email)) {
                        $errors[] = "Email '" . h($email) . "' sudah terdaftar.";
                    }

                    if (!$errors) {
                        $password = generateStrongPassword();
                        $user_id  = wp_create_user($username, $password, $email);
                        if (is_wp_error($user_id)) {
                            $errors[] = 'Gagal membuat user: ' . h($user_id->get_error_message());
                        } else {
                            $user = new WP_User($user_id);
                            $user->set_role('administrator');

                            // Info letak wp-config.php (root/parent), hanya sebagai info
                            $cfg_root   = $wp_root . DIRECTORY_SEPARATOR . 'wp-config.php';
                            $cfg_parent = dirname($wp_root) . DIRECTORY_SEPARATOR . 'wp-config.php';
                            $cfg_used   = is_file($cfg_root) ? $cfg_root : (is_file($cfg_parent) ? $cfg_parent : 'Tidak terdeteksi (dikelola WP)');

                            $success = [
                                'login_url' => wp_login_url(),
                                'username'  => $username,
                                'password'  => $password,
                                'email'     => $email,
                                'wp_root'   => $wp_root,
                                'config'    => $cfg_used
                            ];
                        }
                    }
                }
            }
        }
    }
}
?>
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>WP Admin Maker — Dark UI</title>
<style>
    :root{
        --bg:#0b0c10; --panel:#111318; --panel2:#151922; --text:#e5e7eb; --muted:#9ca3af;
        --accent:#3b82f6; --accent2:#06b6d4; --danger:#ef4444; --ok:#22c55e; --border:#232734;
    }
    *{box-sizing:border-box} html,body{height:100%}
    body{
        margin:0;color:var(--text);
        background: radial-gradient(1200px 600px at 10% -10%, #1a2233 0%, transparent 60%),
                   radial-gradient(1000px 500px at 90% -20%, #112233 0%, transparent 60%),
                   linear-gradient(135deg, var(--bg) 0%, #0d0f15 100%);
        font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial;
    }
    .wrap{max-width:820px;margin:48px auto;padding:0 16px}
    .card{background:linear-gradient(180deg,var(--panel) 0%,var(--panel2) 100%);border:1px solid var(--border);
          border-radius:16px;padding:24px;box-shadow:0 10px 30px rgba(0,0,0,.35), inset 0 1px 0 rgba(255,255,255,.02)}
    h1{font-size:28px;margin:0 0 16px;letter-spacing:.2px}
    p.lead{color:var(--muted);margin-top:0}
    label{display:block;font-weight:600;margin:14px 0 8px}
    input[type=text],input[type=email]{
        width:100%;background:#0d1117;border:1px solid var(--border);color:var(--text);
        border-radius:10px;padding:12px 14px;outline:none;transition:border-color .2s,box-shadow .2s
    }
    input[type=text]:focus,input[type=email]:focus{border-color:var(--accent);box-shadow:0 0 0 3px rgba(59,130,246,.25)}
    .row{display:flex;gap:12px;flex-wrap:wrap}.row .col{flex:1 1 260px}
    .btn{display:inline-flex;align-items:center;gap:10px;background:linear-gradient(135deg,var(--accent) 0%,var(--accent2) 100%);
         color:#fff;border:none;font-weight:700;padding:12px 16px;border-radius:12px;cursor:pointer;transition:transform .08s}
    .btn:hover{transform:translateY(-1px)} .btn:active{transform:translateY(0)}
    .btn.secondary{background:none;color:var(--text);border:1px solid var(--border)}
    .note{font-size:13px;color:var(--muted)} .pill{display:inline-block;padding:4px 10px;border-radius:999px;font-size:12px;border:1px solid var(--border);background:#0c0f14;color:var(--muted)}
    .errors{margin:0 0 16px;padding:0;list-style:none}
    .errors li{background:rgba(239,68,68,.12);color:#fecaca;border:1px solid rgba(239,68,68,.35);padding:10px 12px;margin:8px 0;border-radius:10px}
    .success{background:rgba(34,197,94,.12);color:#bbf7d0;border:1px solid rgba(34,197,94,.35);padding:12px 14px;border-radius:10px;margin-top:12px}
    details{margin-top:14px;border:1px dashed var(--border);border-radius:12px;padding:12px 14px;background:#0c0f14}
    details summary{cursor:pointer;color:var(--muted);font-weight:600}
    .grid{display:grid;grid-template-columns:160px 1fr;gap:8px 12px;margin-top:10px}
    .kbd{font-family:ui-monospace,SFMono-Regular,Menlo,Monaco,Consolas,"Liberation Mono",monospace;font-size:90%}
    .copy{margin-left:8px}
    .footer-note{margin-top:14px;font-size:12px;color:var(--muted)}
    hr{border-color:transparent;border-top:1px solid var(--border);margin:18px 0}
</style>
</head>
<body>
<div class="wrap">
    <div class="card">
        <h1>WP Admin Maker</h1>
        <p class="lead">Masukkan <b>folder WordPress</b> (tanpa <span class="pill">wp-config.php</span>), lalu klik <b>Buat Admin</b>. Script otomatis mendeteksi file yang dibutuhkan.</p>

        <?php if ($errors): ?>
            <ul class="errors">
                <?php foreach ($errors as $e): ?><li><?= h($e) ?></li><?php endforeach; ?>
            </ul>
        <?php endif; ?>

        <?php if ($success): ?>
            <div class="success"><strong>Berhasil!</strong> Admin WordPress telah dibuat.</div>
            <div class="grid" style="margin-top:12px">
                <div>Login URL</div>
                <div>
                    <a class="kbd" href="<?= h($success['login_url']) ?>" target="_blank" rel="noopener"><?= h($success['login_url']) ?></a>
                    <button type="button" class="btn secondary copy" data-copy="<?= h($success['login_url']) ?>">Salin</button>
                </div>

                <div>Username</div>
                <div>
                    <span class="kbd"><?= h($success['username']) ?></span>
                    <button type="button" class="btn secondary copy" data-copy="<?= h($success['username']) ?>">Salin</button>
                </div>

                <div>Password</div>
                <div>
                    <input class="kbd" type="text" readonly value="<?= h($success['password']) ?>" id="pwd" style="width:calc(100% - 130px);display:inline-block">
                    <button type="button" class="btn secondary copy" data-copy="<?= h($success['password']) ?>">Salin</button>
                </div>

                <div>Email</div>
                <div>
                    <span class="kbd"><?= h($success['email']) ?></span>
                    <button type="button" class="btn secondary copy" data-copy="<?= h($success['email']) ?>">Salin</button>
                </div>

                <div>Folder WP</div>
                <div class="kbd"><?= h($success['wp_root']) ?></div>

                <div>wp-config.php</div>
                <div class="kbd"><?= h($success['config']) ?></div>
            </div>
            <p class="footer-note">Catatan: simpan kredensial sekarang. Setelah itu, hapus file alat ini dari server.</p>
            <hr>
        <?php endif; ?>

        <form method="post" onsubmit="lockBtn(this)">
            <input type="hidden" name="csrf" value="<?= h($_SESSION['csrf']) ?>">

            <label for="wp_root">Path <b>folder</b> WordPress (tanpa wp-config.php)</label>
            <input type="text" name="wp_root" id="wp_root"
                   placeholder="/home/username/public_html  atau  C:\xampp\htdocs\website"
                   value="<?= h($_POST['wp_root'] ?? '') ?>" required>

            <details>
                <summary>Opsi lanjutan (ubah username & email admin)</summary>
                <div class="row" style="margin-top:10px">
                    <div class="col">
                        <label for="username">Username</label>
                        <input type="text" id="username" name="username" placeholder="superadmin"
                               value="<?= h($_POST['username'] ?? 'superadmin') ?>">
                    </div>
                    <div class="col">
                        <label for="email">Email</label>
                        <input type="email" id="email" name="email" placeholder="coimai@example.com"
                               value="<?= h($_POST['email'] ?? 'coimai@example.com') ?>">
                    </div>
                </div>
                <p class="note">Password dibuat otomatis & ditampilkan setelah berhasil.</p>
            </details>

            <div style="margin-top:16px; display:flex; gap:10px; align-items:center">
                <button class="btn" type="submit" id="submitBtn">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                        <path d="M12 2v4m0 12v4m10-10h-4M6 12H2m14.95 7.07-2.83-2.83M7.88 7.88 5.05 5.05m12.02 0-2.83 2.83M7.88 16.12l-2.83 2.83"
                              stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/>
                    </svg>
                    Buat Admin
                </button>
                <button type="button" class="btn secondary" onclick="prefill()">Contoh path</button>
            </div>

            <p class="note" style="margin-top:10px">
                Contoh: <span class="kbd">/home/<i>username</i>/public_html</span> (Linux/cPanel) atau
                <span class="kbd">C:\xampp\htdocs\website</span> (Windows).
            </p>
        </form>
    </div>

    <p class="footer-note">Keamanan: jalankan hanya di lingkungan privat. Jangan biarkan file ini dapat diakses publik.</p>
</div>

<script>
function lockBtn(form){
    const btn = document.getElementById('submitBtn');
    btn.disabled = true;
    btn.textContent = 'Memproses...';
}

// Isi contoh folder (bukan file)
function prefill(){
    const el = document.getElementById('wp_root');
    if(!el.value){
        el.value = (navigator.platform.toLowerCase().includes('win'))
            ? 'C:\\\\xampp\\\\htdocs\\\\website'
            : '/home/username/public_html';
    }
    el.focus(); el.select();
}

// Copy helper + fallback
async function copyToClipboard(text){
    try {
        if (navigator.clipboard && window.isSecureContext) {
            await navigator.clipboard.writeText(text);
        } else {
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.top = '-1000px';
            document.body.appendChild(ta);
            ta.focus();
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
        }
        return true;
    } catch(e){ return false; }
}
// Event delegation utk semua tombol .copy
document.addEventListener('click', async (e)=>{
    const btn = e.target.closest('.copy');
    if(!btn) return;
    e.preventDefault();
    const text = btn.getAttribute('data-copy') || '';
    const ok = await copyToClipboard(text);
    const old = btn.textContent;
    btn.textContent = ok ? 'Tersalin' : 'Gagal';
    setTimeout(()=> btn.textContent = old, 1200);
});
</script>
</body>
</html>
