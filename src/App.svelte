<script lang="ts">
    import Chart from 'chart.js/auto';
    import { untrack } from 'svelte';

    // --- Profile system ---
    interface Profile {
        id: string;
        name: string;
        bestLeft: number;
        bestRight: number;
        bestInterval: number | null; // null = no interval recorded yet
        level: number;
        currentExp: number;
        requiredExp: number;
    }


    function loadStoredProfiles(): Profile[] {
        try {
            const saved = localStorage.getItem('cps-profiles');
            if (saved) {
                const parsed: Profile[] = JSON.parse(saved);
                if (Array.isArray(parsed) && parsed.length > 0) return parsed;
            }
        } catch {}
        return [{ id: 'default', name: 'Default', bestLeft: 0, bestRight: 0, bestInterval: null, level: 1, currentExp: 0, requiredExp: 20 }];
    }

    const _storedProfiles = loadStoredProfiles();
    const _initActiveId = (() => { try { return localStorage.getItem('cps-active-profile') ?? 'default'; } catch { return 'default'; } })();
    const _initProfile = _storedProfiles.find(p => p.id === _initActiveId) ?? _storedProfiles[0];

    // --- Click tracking ---
    let leftClicks: number[] = [];
    let rightClicks: number[] = [];
    let peakLeft = $state(_initProfile.bestLeft);
    let peakRight = $state(_initProfile.bestRight);
    let minInterval = $state<number>(_initProfile.bestInterval ?? Infinity);
    let lastClickTime = 0;
    let currentLeft = $state(0);
    let currentRight = $state(0);

    // --- Leveling ---
    let currentExp = $state(_initProfile.currentExp);
    let currentLevel = $state(_initProfile.level);
    let requiredExp = $state(_initProfile.requiredExp);
    let expPercent = $derived(Math.min((currentExp / requiredExp) * 100, 100));
    let expGlow = $state('0 0 10px rgba(88, 166, 255, 0.4)');

    // --- Settings ---
    let particleCount = $state(15);
    let chartMin = $state(0);
    let settingsOpen = $state(false);

    let chartSuggestedMax = $derived(Math.max(15, peakLeft, peakRight));

    // --- Profile UI state ---
    let profiles = $state<Profile[]>(_storedProfiles);
    let activeProfileId = $state(_initProfile.id);
    let panelOpen = $state(false);
    let addingProfile = $state(false);
    let newProfileName = $state('');

    // --- Indicators ---
    let leftActive = $state(false);
    let rightActive = $state(false);

    // --- Canvas refs ---
    let particleCanvas = $state<HTMLCanvasElement>();
    let chartCanvas = $state<HTMLCanvasElement>();

    // --- Derived display values ---
    let theoreticalMax = $derived(minInterval === Infinity ? 0 : 1000 / minInterval);
    let minIntervalDisplay = $derived(minInterval === Infinity ? 'None' : `${minInterval}ms`);
    let activeProfileName = $derived(profiles.find(p => p.id === activeProfileId)?.name ?? 'Default');

    // --- Particles ---
    interface Particle {
        x: number; y: number;
        vx: number; vy: number;
        life: number; color: string; size: number;
    }
    const particles: Particle[] = [];

    // --- Chart history (plain arrays, mutated for Chart.js) ---
    const MAX_HISTORY = 100;
    const leftHistory: number[] = new Array(MAX_HISTORY).fill(0);
    const rightHistory: number[] = new Array(MAX_HISTORY).fill(0);
    const chartLabels: string[] = new Array(MAX_HISTORY).fill('');

    let chart: Chart | undefined;

    // --- Chart.js setup ---
    $effect(() => {
        if (!chartCanvas) return;
        chart = new Chart(chartCanvas.getContext('2d')!, {
            type: 'line',
            data: {
                labels: chartLabels,
                datasets: [
                    {
                        label: "Coby's Left Click CPS",
                        data: leftHistory,
                        borderColor: '#58a6ff',
                        backgroundColor: 'rgba(88, 166, 255, 0.05)',
                        borderWidth: 3, tension: 0.5, pointRadius: 0, fill: true
                    },
                    {
                        label: "Coby's Right Click CPS",
                        data: rightHistory,
                        borderColor: '#f0883e',
                        backgroundColor: 'rgba(240, 136, 62, 0.05)',
                        borderWidth: 3, tension: 0.5, pointRadius: 0, fill: true
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                animation: { duration: 100, easing: 'linear' },
                scales: {
                    y: {
                        min: chartMin, suggestedMax: chartSuggestedMax,
                        grid: { color: 'rgba(48, 54, 61, 0.5)' },
                        ticks: { color: '#8b949e', stepSize: 2 }
                    },
                    x: { display: false }
                },
                plugins: { legend: { display: false } }
            }
        });
        return () => chart?.destroy();
    });

    // --- Particle canvas setup & animation loop ---
    $effect(() => {
        if (!particleCanvas) return;

        function resize() {
            particleCanvas!.width = particleCanvas!.clientWidth;
            particleCanvas!.height = particleCanvas!.clientHeight;
        }
        resize();
        window.addEventListener('resize', resize);

        const pctx = particleCanvas.getContext('2d')!;
        let rafId: number;

        function animate() {
            pctx.clearRect(0, 0, particleCanvas!.width, particleCanvas!.height);
            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.vx *= 0.98;
                p.vy += 0.25;
                p.x += p.vx;
                p.y += p.vy;
                p.life -= 0.02;
                if (p.y > particleCanvas!.height) { p.y = particleCanvas!.height; p.vy *= -0.6; }
                if (p.life <= 0) { particles.splice(i, 1); continue; }
                pctx.globalAlpha = p.life;
                pctx.fillStyle = p.color;
                pctx.beginPath();
                pctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                pctx.fill();
            }
            rafId = requestAnimationFrame(animate);
        }
        rafId = requestAnimationFrame(animate);

        return () => {
            cancelAnimationFrame(rafId);
            window.removeEventListener('resize', resize);
        };
    });

    // --- CPS interval ---
    $effect(() => {
        const id = setInterval(calculateCPS, 50);
        return () => clearInterval(id);
    });

    // --- Sync chartMin and suggestedMax to chart ---
    $effect(() => {
        if (!chart) return;
        chart.options.scales!['y']!.min = chartMin;
        (chart.options.scales!['y'] as any).suggestedMax = chartSuggestedMax;
        chart.update('none');
    });

    // --- Sync profile stats to localStorage ---
    $effect(() => {
        const left = peakLeft;
        const right = peakRight;
        const interval = minInterval === Infinity ? null : minInterval;
        const level = currentLevel;
        const exp = currentExp;
        const req = requiredExp;
        const pid = activeProfileId;
        untrack(() => {
            const updated = profiles.map(p =>
                p.id === pid
                    ? { ...p, bestLeft: left, bestRight: right, bestInterval: interval, level, currentExp: exp, requiredExp: req }
                    : p
            );
            profiles = updated;
            try { localStorage.setItem('cps-profiles', JSON.stringify(updated)); } catch {}
        });
    });

    // --- Helpers ---
    function spawnParticles(x: number, y: number, color: string) {
        if (!particleCanvas) return;
        const rect = particleCanvas.getBoundingClientRect();
        for (let i = 0; i < particleCount; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = Math.random() * 8 + 2;
            particles.push({
                x: x - rect.left, y: y - rect.top,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed - 5,
                life: 1.0, color, size: Math.random() * 2 + 1
            });
        }
    }

    function spawnLevelUpBurst() {
        if (!particleCanvas) return;
        const colors = ['#ff0000', '#ff7f00', '#ffff00', '#00ff00', '#0000ff', '#4b0082', '#8b00ff'];
        for (let i = 0; i < 50; i++) {
            particles.push({
                x: Math.random() * particleCanvas.width, y: -20,
                vx: (Math.random() - 0.5) * 10,
                vy: Math.random() * 8 + 4,
                life: 1.5 + Math.random(),
                color: colors[Math.floor(Math.random() * colors.length)],
                size: Math.random() * 4 + 2
            });
        }
    }

    function updateExp() {
        currentExp++;
        if (currentExp >= requiredExp) {
            currentLevel++;
            currentExp = 0;
            requiredExp = Math.ceil(Math.pow(requiredExp, 1.01));
            expGlow = '0 0 25px rgba(255, 202, 40, 0.8)';
            spawnLevelUpBurst();
            setTimeout(() => { expGlow = '0 0 10px rgba(88, 166, 255, 0.4)'; }, 300);
        }
    }

    // Adaptive CPS: divides by the actual span between the first and last click
    // in the window rather than always using 1000ms. This accurately captures
    // burst clicking — e.g. 10 clicks in 500ms shows ~20 CPS instead of 10.
    // CPS is measured over the most recent 5-click window.
    // The denominator is max(span_between_clicks, time_since_first_click_now),
    // so if you click twice fast then stop, the denominator grows with time and
    // the displayed CPS naturally decays — no phantom spikes from tiny samples.
    const CPS_WINDOW = 5;
    function adaptiveCPS(clicks: number[], now: number): number {
        if (clicks.length === 0) return 0;
        const win = clicks.slice(-CPS_WINDOW);
        const clickSpan = win[win.length - 1] - win[0];
        const timeSpan = now - win[0]; // grows after you stop clicking
        const effectiveSpan = Math.max(clickSpan, timeSpan, 10);
        return ((win.length - 1) / effectiveSpan) * 1000;
    }

    function calculateCPS() {
        const now = Date.now();
        const oneSecondAgo = now - 1000;
        leftClicks = leftClicks.filter(t => t > oneSecondAgo);
        rightClicks = rightClicks.filter(t => t > oneSecondAgo);
        currentLeft = adaptiveCPS(leftClicks, now);
        currentRight = adaptiveCPS(rightClicks, now);
        if (currentLeft > peakLeft) peakLeft = currentLeft;
        if (currentRight > peakRight) peakRight = currentRight;
        leftHistory.shift(); leftHistory.push(currentLeft);
        rightHistory.shift(); rightHistory.push(currentRight);
        chart?.update('none');
    }

    // --- Profile functions ---
    function switchProfile(id: string) {
        const profile = profiles.find(p => p.id === id);
        if (!profile) return;
        activeProfileId = id;
        try { localStorage.setItem('cps-active-profile', id); } catch {}
        peakLeft = profile.bestLeft;
        peakRight = profile.bestRight;
        minInterval = profile.bestInterval ?? Infinity;
        currentLevel = profile.level;
        currentExp = profile.currentExp;
        requiredExp = profile.requiredExp;
        leftClicks = [];
        rightClicks = [];
        leftHistory.fill(0);
        rightHistory.fill(0);
        lastClickTime = 0;
        calculateCPS();
    }

    function createNewProfile() {
        if (!newProfileName.trim()) return;
        const id = `profile-${Date.now()}`;
        const newProf: Profile = {
            id,
            name: newProfileName.trim(),
            bestLeft: 0,
            bestRight: 0,
            bestInterval: null,
            level: 1,
            currentExp: 0,
            requiredExp: 20,
        };
        profiles = [...profiles, newProf];
        try { localStorage.setItem('cps-profiles', JSON.stringify(profiles)); } catch {}
        newProfileName = '';
        addingProfile = false;
        switchProfile(id);
    }

    function deleteProfile(id: string) {
        if (id === 'default') return;
        const updated = profiles.filter(p => p.id !== id);
        profiles = updated;
        try { localStorage.setItem('cps-profiles', JSON.stringify(updated)); } catch {}
        if (activeProfileId === id) switchProfile('default');
    }

    // --- Global event handlers ---
    function handleMousedown(e: MouseEvent) {
        const target = e.target as HTMLElement;
        if (
            target.id === 'reset-btn' || target.closest('#reset-btn') ||
            target.closest('.settings-dropdown') ||
            target.closest('.profiles-panel')
        ) return;

        const now = Date.now();
        if (lastClickTime > 0) {
            const interval = now - lastClickTime;
            if (interval > 0 && interval < minInterval) minInterval = interval;
        }
        lastClickTime = now;

        if (e.button === 0) {
            leftClicks.push(now);
            leftActive = true;
            spawnParticles(e.clientX, e.clientY, '#00ffff');
            updateExp();
        } else if (e.button === 2) {
            rightClicks.push(now);
            rightActive = true;
            spawnParticles(e.clientX, e.clientY, '#ff4444');
            updateExp();
        }
        calculateCPS();
    }

    function handleMouseup(e: MouseEvent) {
        if (e.button === 0) leftActive = false;
        else if (e.button === 2) rightActive = false;
    }

    function handleWindowClick(e: MouseEvent) {
        const target = e.target as HTMLElement;
        // Guard: if the target was removed from the DOM by a reactive re-render
        // before the click bubbled up (e.g. the "+ New Profile" button being swapped
        // out), isConnected will be false — treat that as an in-panel click.
        if (!target.closest('.settings-dropdown')) settingsOpen = false;
        if (target.isConnected && !target.closest('.profiles-panel')) addingProfile = false;
    }

    function reset() {
        peakLeft = 0; peakRight = 0;
        minInterval = Infinity; lastClickTime = 0;
        leftClicks = []; rightClicks = [];
        leftHistory.fill(0); rightHistory.fill(0);
        calculateCPS();
    }
</script>

<svelte:window
    onmousedown={handleMousedown}
    onmouseup={handleMouseup}
    onclick={handleWindowClick}
    oncontextmenu={(e) => e.preventDefault()}
/>

<div id="app">
    <div class="header">
        <h1>Coby's Epic Clicks</h1>
        <div class="header-right">
            <div class="global-stats">
                <div class="main-stat">
                    <span class="main-label">Peak Left</span>
                    <span class="main-value">{Math.floor(peakLeft)}</span>
                </div>
                <div class="main-stat">
                    <span class="main-label">Peak Right</span>
                    <span class="main-value">{Math.floor(peakRight)}</span>
                </div>
                <div class="main-stat">
                    <span class="main-label">Shortest Interval</span>
                    <span class="main-value highlight">{minIntervalDisplay}</span>
                </div>
                <div class="main-stat">
                    <span class="main-label">Theoretical Max</span>
                    <span class="main-value highlight">{Math.floor(theoreticalMax)}</span>
                </div>
            </div>
            <div class="settings-dropdown">
                <button id="settings-toggle" class="icon-btn" onclick={() => settingsOpen = !settingsOpen}>
                    Settings
                </button>
                <div id="settings-menu" class="dropdown-content" class:show={settingsOpen}>
                    <label for="particle-count">Particles per click</label>
                    <input type="range" id="particle-count" min="0" max="50" bind:value={particleCount} />
                    <span id="particle-val">{particleCount}</span>
                    <label for="chart-min">Chart Y minimum</label>
                    <input type="range" id="chart-min" min="0" max="20" step="1" bind:value={chartMin} />
                    <span id="chart-min-val">{chartMin}</span>
                </div>
            </div>
        </div>
    </div>

    <div class="graph-container">
        <canvas id="live-chart" bind:this={chartCanvas}></canvas>
        <canvas id="particle-canvas" bind:this={particleCanvas}></canvas>
        <span class="chart-profile-label">{activeProfileName}</span>
    </div>

    <div class="exp-section">
        <div class="exp-info">
            <span id="level-label">Level {currentLevel}</span>
            <span id="exp-nums">{currentExp} / {requiredExp} XP</span>
        </div>
        <div class="exp-bar-container">
            <div id="exp-bar-fill" style:width="{expPercent}%" style:box-shadow={expGlow}></div>
        </div>
    </div>

    <div class="footer">
        <div class="current-stats">
            <div class="indicator" class:active={leftActive}>
                <span class="label">Left</span>
                <span class="acc-value">{Math.floor(currentLeft)}</span>
            </div>
            <div class="indicator" class:active={rightActive}>
                <span class="label">Right</span>
                <span class="acc-value">{Math.floor(currentRight)}</span>
            </div>
        </div>
        <p class="hint">Left or Right Click anywhere to track CPS</p>
        <button id="reset-btn" onclick={reset}>Reset Stats</button>
    </div>
</div>

<!-- Profile Sidebar -->
<div
    class="profiles-panel"
    class:open={panelOpen || addingProfile}
    role="complementary"
    aria-label="Profiles"
    onmouseenter={() => (panelOpen = true)}
    onmouseleave={() => { if (!addingProfile) panelOpen = false; }}
>
    <div class="profiles-tab"><span>PROFILES</span></div>
    <div class="profiles-content">
        <h2 class="profiles-heading">Profiles</h2>
        <div class="profiles-list">
            {#each profiles as profile (profile.id)}
                <div
                    class="profile-card"
                    class:active={profile.id === activeProfileId}
                    role="button"
                    tabindex="0"
                    onclick={() => switchProfile(profile.id)}
                    onkeydown={(e) => { if (e.key === 'Enter' || e.key === ' ') switchProfile(profile.id); }}
                >
                    <div class="profile-header">
                        <span class="profile-name">{profile.name}</span>
                        {#if profile.id !== 'default'}
                            <button
                                class="delete-profile-btn"
                                onclick={(e) => { e.stopPropagation(); deleteProfile(profile.id); }}
                            >×</button>
                        {/if}
                    </div>
                    <div class="profile-stats-row">
                        <span>Lvl {profile.level}</span>
                        <span>L {Math.floor(profile.bestLeft)}</span>
                        <span>R {Math.floor(profile.bestRight)}</span>
                        <span>Max {profile.bestInterval ? Math.floor(1000 / profile.bestInterval) : '—'}</span>
                    </div>
                </div>
            {/each}
        </div>
        {#if addingProfile}
            <div class="new-profile-form">
                <input
                    class="profile-input"
                    type="text"
                    placeholder="Profile name..."
                    bind:value={newProfileName}
                    onkeydown={(e) => { if (e.key === 'Enter') createNewProfile(); }}
                />
                <div class="form-actions">
                    <button class="form-btn create-btn" onclick={createNewProfile}>Create</button>
                    <button class="form-btn cancel-btn" onclick={() => { addingProfile = false; newProfileName = ''; }}>Cancel</button>
                </div>
            </div>
        {:else}
            <button class="add-profile-btn" onclick={() => (addingProfile = true)}>+ New Profile</button>
        {/if}
    </div>
</div>
