const [videoAtivo, setVideoAtivo] = useState<number | null>(null);'use client';
import { useState } from 'react';

export default function Home() {
  const [videoAtivo, setVideoAtivo] = useState<number | null>(null);

  const whatsappNumber = "5511999999999"; 
  const message = encodeURIComponent("Olá, Guilherme! Vi o teu portfólio e gostaria de entender como podemos melhorar os vídeos da minha página para aumentar as vendas.");
  const whatsappLink = `https://wa.me/${whatsappNumber}?text=${message}`;

  const projetos = [
    {
      id: 1,
      titulo: "Comercial Premium - Drinks",
      categoria: "Redes Sociais / Conversão",
      thumbnail: "https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?q=80&w=800&auto=format&fit=crop", 
      videoUrl: "https://www.youtube-nocookie.com/embed/khd1Kw6n-x0?autoplay=1&modestbranding=1"
    },
    {
      id: 2,
      titulo: "Edição Dinâmica - Skate Session",
      categoria: "Redes Sociais / Ritmo",
      thumbnail: "https://images.unsplash.com/photo-1547447134-cd3f5c716030?q=80&w=800&auto=format&fit=crop",
      videoUrl: "https://www.youtube-nocookie.com/embed/eP1vyP48dnk?autoplay=1&modestbranding=1"
    },
    {
      id: 3,
      titulo: "Animação e Motion Graphics",
      categoria: "Design Visual / Impacto",
      thumbnail: "https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=800&auto=format&fit=crop",
      videoUrl: "https://www.youtube-nocookie.com/embed/uHAX-6LMaQA?autoplay=1&modestbranding=1"
    }
  ];

  return (
    <main className="bg-slate-50 min-h-screen font-sans">
      <section className="py-24 px-6 max-w-5xl mx-auto text-left flex flex-col justify-center min-h-[60vh]">
        <h1 className="text-sm font-semibold tracking-widest text-blue-600 uppercase mb-4">Guilherme Lopes &bull; Produção e Edição</h1>
        <h2 className="text-4xl md:text-6xl font-bold tracking-tight text-slate-900 leading-tight max-w-4xl">
          Edição de vídeo estratégica para marcas que precisam converter.
        </h2>
        <p className="mt-6 text-xl text-slate-600 max-w-2xl leading-relaxed">
          Criação de conteúdos dinâmicos para Instagram e Facebook com qualidade profissional, utilizando o ecossistema do DaVinci Resolve para prender a atenção do público do início ao fim e aumentar suas vendas e se destacar da concorrência.
        </p>
      </section>

      <section className="py-20 px-6 max-w-7xl mx-auto">
        <h2 className="text-3xl font-bold text-slate-900 mb-12 tracking-tight">Projetos</h2>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-8 items-start">
          {projetos.map((projeto) => (
            <div key={projeto.id} className="bg-white rounded-xl overflow-hidden shadow-sm hover:shadow-md transition-all duration-300 border border-slate-100 flex flex-col h-full">
              <div className="relative w-full aspect-[9/16] bg-black overflow-hidden cursor-pointer">
                {videoAtivo === projeto.id ? (
                  <iframe 
                    src={projeto.videoUrl} 
                    title={projeto.titulo} 
                    className="absolute inset-0 w-full h-full object-cover" 
                    allow="autoplay;
