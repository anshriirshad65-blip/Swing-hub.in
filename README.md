export default function SwingMachineStore() {
  const products = [
    {
      id: 1,
      name: 'Industrial Swing Machine X1',
      price: '₹24,999',
      image: 'https://images.unsplash.com/photo-1517048676732-d65bc937f952?q=80&w=1200&auto=format&fit=crop'
    },
    {
      id: 2,
      name: 'Automatic Swing Machine Pro',
      price: '₹39,999',
      image: 'https://images.unsplash.com/photo-1520607162513-77705c0f0d4a?q=80&w=1200&auto=format&fit=crop'
    },
    {
      id: 3,
      name: 'Heavy Duty Swing Machine',
      price: '₹54,999',
      image: 'https://images.unsplash.com/photo-1565106430482-8f6e74349ca1?q=80&w=1200&auto=format&fit=crop'
    }
  ]

  return (
    <div className="min-h-screen bg-black text-white">
      {/* Navbar */}
      <nav className="flex items-center justify-between px-8 py-5 border-b border-gray-800 sticky top-0 bg-black/90 backdrop-blur z-50">
        <h1 className="text-3xl font-bold tracking-wide">Swing Machine</h1>

        <div className="flex gap-6 text-gray-300">
          <a href="#home" className="hover:text-white transition">Home</a>
          <a href="#products" className="hover:text-white transition">Products</a>
          <a href="#contact" className="hover:text-white transition">Contact</a>
        </div>
      </nav>

      {/* Hero Section */}
      <section
        id="home"
        className="relative h-[85vh] flex items-center justify-center text-center overflow-hidden"
      >
        <img
          src="https://images.unsplash.com/photo-1509395176047-4a66953fd231?q=80&w=1400&auto=format&fit=crop"
          className="absolute inset-0 w-full h-full object-cover opacity-30"
        />

        <div className="relative z-10 max-w-3xl px-6">
          <h2 className="text-5xl md:text-7xl font-extrabold mb-6 leading-tight">
            Advanced Swing Machine Store
          </h2>

          <p className="text-gray-300 text-lg md:text-xl mb-8">
            Buy Premium Quality Swing Machines Online with Fast Delivery & Secure Payment.
          </p>

          <div className="flex gap-4 justify-center flex-wrap">
            <a
              href="#products"
              className="bg-white text-black px-8 py-4 rounded-2xl font-semibold hover:scale-105 transition"
            >
              Shop Now
            </a>

            <a
              href="https://wa.me/911234567890"
              className="border border-white px-8 py-4 rounded-2xl hover:bg-white hover:text-black transition"
            >
              WhatsApp Order
            </a>
          </div>
        </div>
      </section>

      {/* Products */}
      <section id="products" className="px-8 py-20 max-w-7xl mx-auto">
        <div className="text-center mb-14">
          <h3 className="text-4xl font-bold mb-3">Featured Machines</h3>
          <p className="text-gray-400">Premium Swing Machines for Industrial & Commercial Use</p>
        </div>

        <div className="grid md:grid-cols-3 gap-8">
          {products.map((product) => (
            <div
              key={product.id}
              className="bg-zinc-900 rounded-3xl overflow-hidden border border-gray-800 hover:scale-105 transition duration-300 shadow-2xl"
            >
              <img
                src={product.image}
                alt={product.name}
                className="h-64 w-full object-cover"
              />

              <div className="p-6">
                <h4 className="text-2xl font-semibold mb-3">{product.name}</h4>
                <p className="text-gray-400 mb-4">
                  High quality machine with modern technology and long-lasting performance.
                </p>

                <div className="flex items-center justify-between">
                  <span className="text-2xl font-bold">{product.price}</span>

                  <button className="bg-white text-black px-5 py-2 rounded-xl font-semibold hover:scale-105 transition">
                    Buy Now
                  </button>
                </div>
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* Features */}
      <section className="bg-zinc-950 py-20 px-8">
        <div className="max-w-6xl mx-auto grid md:grid-cols-4 gap-6">
          {[
            'Fast Delivery',
            'Premium Quality',
            '24/7 Support',
            'Secure Payment'
          ].map((item, index) => (
            <div
              key={index}
              className="bg-black border border-gray-800 rounded-2xl p-8 text-center shadow-lg"
            >
              <h5 className="text-2xl font-bold mb-2">{item}</h5>
              <p className="text-gray-400 text-sm">
                Best service with trusted support and secure system.
              </p>
            </div>
          ))}
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="py-20 px-8 max-w-5xl mx-auto">
        <div className="bg-zinc-900 border border-gray-800 rounded-3xl p-10">
          <h3 className="text-4xl font-bold mb-6 text-center">Contact Us</h3>

          <div className="grid md:grid-cols-2 gap-6">
            <input
              type="text"
              placeholder="Your Name"
              className="bg-black border border-gray-700 rounded-xl p-4 outline-none"
            />

            <input
              type="email"
              placeholder="Your Email"
              className="bg-black border border-gray-700 rounded-xl p-4 outline-none"
            />
          </div>

          <textarea
            placeholder="Your Message"
            rows="5"
            className="w-full mt-6 bg-black border border-gray-700 rounded-xl p-4 outline-none"
          ></textarea>

          <button className="mt-6 bg-white text-black px-8 py-4 rounded-2xl font-bold hover:scale-105 transition">
            Send Message
          </button>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t border-gray-800 py-8 text-center text-gray-500">
        © 2026 Swing Machine Store. All Rights Reserved.
      </footer>
    </div>
  )
}
