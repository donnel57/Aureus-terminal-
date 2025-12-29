<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aureus Liquid Terminal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');
        body { font-family: 'Inter', sans-serif; background-color: #050506; margin: 0; }
        .glass-morphic {
            background: rgba(18, 18, 20, 0.7);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
        }
        @keyframes slide-in {
            from { transform: translateX(100%) scale(0.9); opacity: 0; }
            to { transform: translateX(0) scale(1); opacity: 1; }
        }
        .animate-slide-in {
            animation: slide-in 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useMemo, useCallback, useRef } = React;
        
        // Lucide Icon Wrapper for React
        const Icon = ({ name, ...props }) => {
            const [iconHtml, setIconHtml] = useState('');
            useEffect(() => {
                if (window.lucide) {
                    const icon = window.lucide.icons[name];
                    if (icon) setIconHtml(icon.toSvg(props));
                }
            }, [name]);
            return <span dangerouslySetInnerHTML={{ __html: iconHtml }} />;
        };

        const API_KEY = "0b4d6852a33a4220a701bba8043ffc82"; 
        const BASE_URL = "https://api.twelvedata.com";

        const calculateEMA = (data, p) => {
            const k = 2 / (p + 1);
            let ema = data[0];
            return data.map(v => (ema = (v * k) + (ema * (1 - k))));
        };

        const calculateRSI = (data, p = 14) => {
            let gains = 0, losses = 0;
            return data.map((v, i) => {
                if (i === 0) return null;
                const diff = v - data[i-1];
                diff >= 0 ? gains += diff : losses -= diff;
                if (i < p) return null;
                const avgG = gains / p; const avgL = Math.abs(losses / p);
                return 100 - (100 / (1 + (avgG / (avgL || 0.0001))));
            });
        };

        function App() {
            const [symbol, setSymbol] = useState('XAU/USD');
            const [pinnedSymbol, setPinnedSymbol] = useState('XAU/USD');
            const [priceData, setPriceData] = useState([]);
            const [loading, setLoading] = useState(false);
            const [error, setError] = useState(null);
            const [notifications, setNotifications] = useState([]);
            const audioRef = useRef(new Audio('https://assets.mixkit.co/active_storage/sfx/2869/2869-preview.mp3'));

            const fetchStats = useCallback(async (target) => {
                setLoading(true);
                try {
                    const res = await fetch(`${BASE_URL}/time_series?symbol=${target}&interval=5min&outputsize=80&apikey=${API_KEY}`);
                    const data = await res.json();
                    if (data.status === "error") throw new Error(data.message);
                    setPriceData(data.values.map(v => parseFloat(v.close)).reverse());
                } catch (err) { setError(err.message); }
                finally { setLoading(false); }
            }, []);

            useEffect(() => {
                fetchStats(symbol);
                const itv = setInterval(() => fetchStats(symbol), 30000);
                return () => clearInterval(itv);
            }, [symbol, fetchStats]);

            const pushNotify = (msg, type) => {
                const id = Date.now();
                setNotifications(prev => [{ id, msg, type }, ...prev].slice(0, 3));
                audioRef.current.play().catch(() => {});
                setTimeout(() => setNotifications(prev => prev.filter(n => n.id !== id)), 5000);
            };

            const analysis = useMemo(() => {
                if (priceData.length < 30) return null;
                const cur = priceData[priceData.length - 1];
                const rsi = calculateRSI(priceData).pop();
                const emaShort = calculateEMA(priceData, 12).pop();
                const emaLong = calculateEMA(priceData, 26).pop();
                
                let score = 0;
                if (rsi < 30) score += 2; if (rsi > 70) score -= 2;
                if (cur > emaShort && emaShort > emaLong) score += 1.5;
                if (cur < emaShort && emaShort < emaLong) score -= 1.5;

                let signal = "NEUTRAL";
                let color = "text-[#D4AF37]";
                if (score >= 3) { signal = "STRONG BUY"; color = "text-emerald-400"; }
                else if (score >= 1) { signal = "BUY"; color = "text-emerald-500/80"; }
                else if (score <= -3) { signal = "STRONG SELL"; color = "text-rose-600"; }
                else if (score <= -1) { signal = "SELL"; color = "text-rose-500/80"; }

                return { signal, score, price: cur, rsi, color };
            }, [priceData]);

            useEffect(() => {
                if (analysis?.signal.includes("STRONG")) {
                    pushNotify(`${symbol}: ${analysis.signal} detected at ${analysis.price}`, 'gold');
                }
            }, [analysis?.signal, symbol]);

            return (
                <div className="min-h-screen bg-[#050506] text-white p-6 overflow-hidden relative">
                    <div className="fixed inset-0 overflow-hidden pointer-events-none">
                        <div className="absolute top-[-10%] left-[-10%] w-[50%] h-[50%] bg-rose-900/20 blur-[120px] rounded-full" />
                        <div className="absolute bottom-[-10%] right-[-10%] w-[50%] h-[50%] bg-[#D4AF37]/10 blur-[120px] rounded-full" />
                    </div>

                    <svg className="hidden">
                        <filter id="liquid-glass">
                            <feTurbulence type="fractalNoise" baseFrequency="0.015" numOctaves="3" result="noise" />
                            <feDisplacementMap in="SourceGraphic" in2="noise" scale="10" />
                        </filter>
                    </svg>

                    <div className="max-w-6xl mx-auto relative z-10">
                        <div className="fixed top-6 right-6 z-50 flex flex-col gap-3">
                            {notifications.map(n => (
                                <div key={n.id} className="glass-morphic px-6 py-4 rounded-2xl border border-[#D4AF37]/30 shadow-2xl flex items-center gap-4 animate-slide-in">
                                    <div className="p-2 bg-[#D4AF37] rounded-lg"><Icon name="bell-ring" size="16" color="#000" /></div>
                                    <div className="text-sm font-bold text-white">{n.msg}</div>
                                </div>
                            ))}
                        </div>

                        <header className="flex flex-col md:flex-row justify-between items-center mb-12 gap-6">
                            <div className="flex items-center gap-5">
                                <div className="w-14 h-14 bg-gradient-to-br from-[#D4AF37] to-rose-600 rounded-2xl flex items-center justify-center shadow-lg">
                                    <Icon name="gem" size="28" color="#000" />
                                </div>
                                <div>
                                    <h1 className="text-3xl font-black tracking-tighter">AUREUS <span className="text-[#D4AF37]">LIQUID</span></h1>
                                    <div className="flex items-center gap-2">
                                        <span className="h-1.5 w-1.5 rounded-full bg-emerald-500 animate-ping" />
                                        <span className="text-[10px] font-black text-slate-500 uppercase tracking-[0.3em]">Neural Live Stream</span>
                                    </div>
                                </div>
                            </div>
                            <div className="flex items-center gap-3 w-full md:w-auto">
                                <input 
                                    className="bg-white/5 border border-white/10 rounded-2xl py-3 px-6 outline-none focus:border-[#D4AF37]/50 font-bold"
                                    placeholder="Search Market..."
                                    onKeyDown={e => e.key === 'Enter' && setSymbol(e.target.value.toUpperCase())}
                                />
                                <button 
                                    onClick={() => setPinnedSymbol(symbol)}
                                    className={`p-3 rounded-2xl border ${pinnedSymbol === symbol ? 'bg-[#D4AF37] text-black' : 'bg-white/5 border-white/10'}`}
                                >
                                    <Icon name="pin" size="20" />
                                </button>
                            </div>
                        </header>

                        <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
                            <div className="lg:col-span-8 relative glass-morphic rounded-[3rem] p-12 border border-white/10 overflow-hidden">
                                <div className="absolute inset-0 opacity-40" style={{ filter: 'url(#liquid-glass)' }} />
                                <div className="relative z-10">
                                    <h2 className="text-slate-400 font-black text-xs uppercase tracking-[0.4em] mb-2">Primary Asset</h2>
                                    <div className="text-6xl font-black tracking-tighter mb-10">{symbol}</div>
                                    <div className={`text-8xl font-black tracking-tighter leading-none ${analysis?.color}`}>
                                        {analysis?.signal || 'LOADING'}
                                    </div>
                                    <div className="mt-8 text-4xl font-mono">{analysis?.price.toFixed(2) || '---'}</div>
                                </div>
                            </div>
                            <div className="lg:col-span-4 space-y-6">
                                <div className="glass-morphic p-8 rounded-[2rem] border border-white/10">
                                    <h3 className="text-xs font-black uppercase tracking-widest mb-4">RSI Momentum</h3>
                                    <div className="text-4xl font-black text-[#D4AF37]">{analysis?.rsi?.toFixed(1) || '0.0'}</div>
                                </div>
                                <div className="glass-morphic p-8 rounded-[2rem] border border-white/10">
                                    <h3 className="text-xs font-black uppercase tracking-widest mb-4">Pinned Focus</h3>
                                    <div className="text-xl font-black">{pinnedSymbol}</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>

