# CGAN MNIST Digit Generator

An interactive MNIST handwritten digit generation system based on Conditional GAN.

## Features

- Generate MNIST-style handwritten digits from user-selected numbers
- Control stroke thickness and digit slant
- Web-based interactive frontend
- Responsive design for desktop and mobile devices
- Backend API for CGAN image generation
- Local network demonstration support

## Tech Stack

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- Flask
- CGAN model

## Project Structure

- `main` branch: frontend web interface
- `server` branch: backend model and API service

## My Contributions

- Designed and implemented the frontend interface
- Built responsive layouts for desktop and mobile devices
- Connected frontend requests to backend generation API
- Added parameter controls for thickness and slant
- Managed GitHub version control and project integration

## API Example

```bash
curl -o digit3.png "http://101.76.221.147:8000/generate?digit=3&num=16&nrow=8&thickness=0.6&slant=0.5&clean=1"
