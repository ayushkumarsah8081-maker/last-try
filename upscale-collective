import { useEffect, useState } from 'react';
import Navigation from './components/Navigation';
import Hero from './components/Hero';
import Services from './components/Services';
import Portfolio from './components/Portfolio';
import WhyUs from './components/WhyUs';
import Process from './components/Process';
import Testimonials from './components/Testimonials';
import FinalCTA from './components/FinalCTA';
import Footer from './components/Footer';
import FloatingParticles from './components/FloatingParticles';

function ScrollProgress() {
  const [progress, setProgress] = useState(0);

  useEffect(() => {
    const handleScroll = () => {
      const scrollTop = window.scrollY;
      const docHeight = document.documentElement.scrollHeight - window.innerHeight;
      setProgress((scrollTop / docHeight) * 100);
    };

    window.addEventListener('scroll', handleScroll, { passive: true });
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  return (
    <div className="fixed top-0 left-0 right-0 h-0.5 z-[60]">
      <div
        className="h-full transition-all duration-150"
        style={{
          width: `${progress}%`,
          background: 'linear-gradient(90deg, #00d4ff, #a855f7, #ec4899)',
          boxShadow: '0 0 10px rgba(0, 212, 255, 0.5)',
        }}
      />
    </div>
  );
}

export default function App() {
  return (
    <div className="relative min-h-screen bg-[#030308] text-white overflow-x-hidden">
      {/* Scroll progress bar */}
      <ScrollProgress />

      {/* Floating particles overlay */}
      <FloatingParticles />

      {/* Navigation */}
      <Navigation />

      {/* Main content */}
      <main className="relative z-20">
        <Hero />
        <Services />
        <Portfolio />
        <WhyUs />
        <Process />
        <Testimonials />
        <FinalCTA />
      </main>

      {/* Footer */}
      <Footer />
    </div>
  );
}
