

import './App.css'

function App() {
  const properties = [
    {
      title: 'House with Basement',
      location: 'Bhitaari, Varanasi',
      video: 'property1.mp4',
    },
    {
      title: 'Available Property',
      location: 'Rohania, Varanasi',
      video: 'property2.mp4',
    },
    {
      title: 'Available Property',
      location: 'Rohania, Chitaipur Varanasi',
      video: 'property3.mp4',
    },
    {
      title: 'Available Property',
      location: 'Rohania, Varanasi',
      video: 'property4.mp4',
    },
    
  ]

  return (
    <div className="website">

      <nav className="navbar">
        <h1>BHUMISETU</h1>

        <div className="nav-links">
          <a href="#home">Home</a>
          <a href="#availability">Current Availability</a>
          <a href="#about">About</a>
          <a href="#contact">Contact</a>
        </div>
      </nav>

      <section className="hero" id="home">
        <h2>Find Your Property with Bhumisetu</h2>

        <p>
          Your trusted connection for buying
          and renting properties.
        </p>

        <a href="#availability" className="main-button">
          View Available Properties
        </a>
      </section>

      <section className="availability" id="availability">
        <h2>Current Availability</h2>

        <p className="subtitle">
          Explore properties currently available with us.
        </p>

        <div className="property-grid">
          {properties.map((property, index) => (
            <div className="property-card" key={property.video}>
              <video
                controls
                playsInline
                preload="metadata"
                className="property-video"
              >
                <source
                  src={`/properties/${property.video}`}
                  type="video/mp4"
                />
                Your browser does not support video.
              </video>

              <div className="property-info">
                <h3>{property.title}</h3>
                <p>📍 {property.location}</p>
                <p>Contact us for price and details.</p>
              </div>
            </div>
          ))}
        </div>
      </section>

      <section className="about" id="about">
        <h2>About Bhumisetu</h2>

        <p>
          Bhumisetu connects people looking to buy,
          sell or rent properties. We aim to make
          property searching simple and convenient.
        </p>
      </section>

      <section className="contact" id="contact">
        <p className="section-tag">GET IN TOUCH</p>
        <h2>Meet Our Founder</h2>

        <div className="founder-card">
          <img
  src="/founder/sanjay.jpeg"
  alt="Sanjay Mishra - Founder of Bhumisetu"
  className="founder-photo"
/>
          <h3>Sanjay Mishra</h3>
          <p className="designation">
            Founder & Administrator
          </p>

          <p>
            📞 <a href="tel:+917525970005">
              +91 7525970005
            </a>
          </p>

        </div>
      </section>

      <footer>
        <h3>BHUMISETU</h3>
        <p>Connecting People with Properties.</p>
        <p>© 2026 Bhumisetu. All rights reserved.</p>
      </footer>

    </div>
  )
}

export default App
