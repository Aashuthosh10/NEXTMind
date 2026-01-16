# NEXTMind – Nextcloud Talk Integration Platform

## Overview

NEXTMind is an **enterprise-grade** integration platform that enhances Nextcloud Talk with an intelligent floating chat widget, seamless messaging capabilities, and AI-powered assistance. It delivers a modern, iOS-inspired user experience that integrates natively with existing Nextcloud infrastructure for unified collaboration across web and mobile environments.

## Key Features

### Core Functionality

- **Floating Chat Widget**: iOS-style, draggable floating widget with glassmorphism styling that appears globally across all Nextcloud pages for quick access to conversations.
- **Real-Time Messaging**: Seamless integration with the Nextcloud Talk API for instant messaging, room listing, and conversation management.
- **AI Chatbot**: Built-in virtual assistant powered by external AI models, designed to help users with Nextcloud-related queries and support workflows.
- **Group Management**: Tools for creating groups, managing participants, and handling role assignments to support structured team collaboration.
- **Video & Audio Calls**: Native use of Nextcloud Talk's audio/video conferencing stack for one-to-one and group calls.
- **Dashboard Widget**: Dedicated Nextcloud dashboard widget providing at-a-glance access to recent messages and active conversations.
- **Cross-Platform Compatibility**: Responsive UI optimized for desktop, tablet, and mobile, including modern mobile browsers on iOS and Android.

### Technical Highlights

- **Zero-Dependency Injection**: Standalone JavaScript integration that does not require additional frontend frameworks to embed the widget.
- **Performance Optimized**: Hardware-accelerated animations targeting 60fps using `requestAnimationFrame` for smooth drag and transition effects.
- **Position Persistence**: Widget position and user preferences are stored via `localStorage` to provide a consistent layout across sessions.
- **Smart Positioning**: Intelligent detection of viewport boundaries to keep the widget visible and accessible while dragging.
- **Non-Intrusive Integration**: Designed to coexist with other Nextcloud apps without DOM conflicts or breaking existing UI flows.

## Technology Stack

- **Frontend**: Vanilla JavaScript (ES6+), CSS3, with optional Vue.js 3 components for advanced UI.
- **Backend**: PHP 8.0+ using the Nextcloud App Framework for app logic and API orchestration.
- **Containerization**: Docker Compose for local development and reproducible deployment environments.
- **Build Tools**: Webpack 5 and Babel for asset bundling and transpilation.
- **Integration**: Nextcloud Talk API v4 and Nextcloud Dashboard API for deep platform integration.
- **Dependencies**: Minimal third-party dependencies, with optional `anime.js` for advanced animation effects.

## Architecture

### Component Structure

```bash
NEXTMind/
├── next_cloud/
│   ├── my-nextcloud-app/         # Main Nextcloud app
│   │   ├── appinfo/              # App metadata and routing
│   │   ├── lib/                  # PHP backend logic
│   │   ├── js/                   # Vue.js components and services
│   │   └── templates/            # PHP templates
│   └── next-cloud/               # Integration scripts and utilities
│       ├── integrate-widget.js   # Main floating widget implementation
│       ├── dashboardtalk/        # Dashboard widget app
│       └── docker-compose.yml    # Development environment
└── package.json                  # Project dependencies
```

### Integration Points

1. **Nextcloud Talk API**: Direct integration with `/ocs/v2.php/apps/spreed/api/v4/` endpoints for rooms, messages, and room details.
2. **Nextcloud Dashboard API**: Custom dashboard widget registration using Nextcloud dashboard providers.
3. **Global Script Injection**: Automatic widget loading on all Nextcloud pages through the Application boot method.

## Installation & Setup

### Prerequisites

- Nextcloud Server 25.0 or higher.
- PHP 8.0 or higher.
- Node.js 16+ and npm for building frontend assets.
- Docker and Docker Compose for development.
- Composer for PHP dependencies.

### Installation Steps

1. **Clone the Repository**

   ```bash
   git clone https://github.com/Aashuthosh10/NEXTMind.git
   cd NEXTMind
   ```

2. **Deploy to Nextcloud**

   ```bash
   # Copy the app directory to the Nextcloud apps folder
   cp -r final_nextmind/next_cloud/my-nextcloud-app /path/to/nextcloud/apps/

   # Copy the dashboard widget (optional)
   cp -r final_nextmind/next_cloud/next-_cloud/dashboardtalk /path/to/nextcloud/apps/
   ```

3. **Install Frontend Dependencies**

   ```bash
   cd /path/to/nextcloud/apps/my-nextcloud-app
   npm install
   npm run build
   ```

4. **Enable the App**

   - Log in to your Nextcloud instance as an administrator.
   - Navigate to the **Apps** section.
   - Locate **"My Nextcloud App"** in the disabled apps list and click **Enable**.

### Configure Widget (Optional – Standalone Injection)

The widget can also be injected without a full app install:

- Include the script in a page:

  ```html
  <script src="path/to/integrate-widget.js"></script>
  ```

- Or inject via browser console in Nextcloud:

  ```js
  // Copy contents of INJECT-WIDGET-TO-NEXTCLOUD.js
  // Paste into browser console and execute
  ```

### Docker Development Environment

For local development and testing:

```bash
cd final_nextmind/next_cloud/next-_cloud
docker-compose up -d
```

Access Nextcloud at `http://localhost:8080` with default credentials:

- Username: `admin`
- Password: `admin123`

## Configuration

### Widget Customization

The floating widget is configured via `integrate-widget.js` with the following properties:

- **Position**: Bottom-right by default, fully draggable by the user.
- **Colors**: Uses Nextcloud theme colors (e.g., `#036396`, `#5856D6`).
- **Animations**: Smooth, spring-like transitions for open/close and drag interactions.
- **Features**: Toggleable AI chatbot, quick actions, notifications, and conversation shortcuts.

### API Configuration

The app integrates with Nextcloud Talk API endpoints:

- `GET /ocs/v2.php/apps/spreed/api/v4/room` – Retrieve all conversations.
- `GET /ocs/v2.php/apps/spreed/api/v4/chat/{token}` – Get conversation messages.
- `POST /ocs/v2.php/apps/spreed/api/v4/chat/{token}` – Send messages.
- `GET /ocs/v2.php/apps/spreed/api/v4/room/{token}` – Get room details.

Authentication is handled via the existing Nextcloud session, reusing the platform's security context.

## Usage

### As a Nextcloud App

Once installed and enabled, the floating widget automatically appears on all Nextcloud pages. Users can:

- Open the widget from the floating button in the bottom-right corner.
- Drag the widget to reposition it anywhere on the screen.
- Interact with features:
  - Chat with the AI assistant.
  - View recent messages and active rooms.
  - Create new conversations and manage groups/participants.
  - Initiate video and audio calls via Nextcloud Talk.

### As a Standalone Widget

The widget can be embedded into any web page:

```html
<script src="path/to/integrate-widget.js"></script>
```

Or injected live into a Nextcloud session using the browser console script mentioned above.

## Development

### Building Frontend Assets

```bash
cd final_nextmind/next_cloud/my-nextcloud-app
npm install
npm run dev    # Development build with watch mode
npm run build  # Production build
```

### Project Structure

- `integrate-widget.js`: Main floating widget implementation (~967 lines).
- `dashboardtalk/`: Nextcloud dashboard widget app.
- `my-nextcloud-app/`: Main integration app (Vue components, routes, and backend glue code).
- `docker-compose.yml`: Development environment configuration.

### Code Organization

- PHP classes in `lib/` following PSR-4 autoloading conventions.
- JavaScript modules in `js/` with Vue 3 Composition API components.
- Templates in `templates/` for server-rendered views.
- Assets compiled via Webpack and served through the Nextcloud app pipeline.

## Browser Compatibility

- Chrome / Edge 90+.
- Firefox 88+.
- Safari 14+.
- Mobile Safari (iOS 14+).
- Chrome Mobile (Android 10+).

## Security Considerations

- All API requests rely on Nextcloud's built-in authentication and session handling.
- CSRF protection through Nextcloud security tokens.
- XSS prevention via input sanitization and safe rendering practices.
- CORS handling for cross-origin calls where applicable.
- Designed to comply with Nextcloud Content Security Policy configurations.

## Performance

- **Initial Load**: Widget injection time typically under 100ms on modern browsers.
- **Animation Performance**: Consistent 60fps animations for drag and transitions on supported hardware.
- **Memory Footprint**: Approximately under 2MB additional memory usage in typical scenarios.
- **Network**: Assets are loaded once and persist across navigation, minimizing extra network overhead.

## Troubleshooting

### Widget Not Appearing

- Confirm the app is enabled in the Nextcloud admin **Apps** section.
- Check the browser console (F12) for JavaScript errors.
- Ensure `integrate-widget.js` is reachable and served correctly.
- Clear browser cache and perform a hard refresh (e.g., `Ctrl+F5`).

### API Connection Issues

- Verify the Nextcloud Talk app is installed and enabled.
- Check accessibility of the Talk API endpoints.
- Confirm the current user has permission to access the relevant rooms.
- Inspect Nextcloud logs for authentication or permission errors.

### Docker Issues

```bash
# Check container status
docker ps --filter "name=nextcloud"

# View logs
docker logs nextcloud_main

# Restart containers
docker-compose restart
```

## Roadmap

### Planned Features

- [ ] Enhanced AI chatbot with multi-language support.
- [ ] Customizable widget themes and tenant-specific branding.
- [ ] Advanced notification filtering and per-room controls.
- [ ] Widget analytics and usage telemetry for admins.
- [ ] Progressive Web App (PWA) support.
- [ ] Desktop application integration for richer notifications.

### Known Limitations

- Widget requires JavaScript to be enabled in the browser.
- Some capabilities depend on the availability and configuration of the Nextcloud Talk app.
- AI chatbot features require external AI API configuration and valid credentials.

## Contributing

Contributions are welcome. To propose changes:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/amazing-feature`.
3. Commit your changes: `git commit -m 'Add amazing feature'`.
4. Push the branch: `git push origin feature/amazing-feature`.
5. Open a Pull Request describing your changes and rationale.

## License

This project is distributed under the AGPL-3.0 License. See the `LICENSE` file for complete terms and conditions.

## Support & Documentation

- Project documentation: See `final_nextmind/next_cloud/next-_cloud/` for in-depth implementation guides.
- Nextcloud documentation: Refer to the official Nextcloud Developer Documentation.
- Talk API documentation: Consult the Nextcloud Talk API Reference for endpoint and parameter details.

## Contact & Acknowledgments

- **Project Maintainer**: Aashuthosh10.
- **Special Thanks**:
  - Nextcloud GmbH for the Nextcloud and Talk platforms and APIs.
  - The open-source community for ongoing feedback and contributions.
