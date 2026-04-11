---
name: yjs
description: |
  Implement real-time collaborative features using Yjs CRDT library.
  Use when user mentions Yjs, CRDT, real-time collaboration, collaborative editing,
  Google Docs clone, multiplayer cursors, live cursors, shared state,
  document synchronization, conflict-free replication, websocket sync,
  multiplayer canvas, or wants to add collaboration to React/Vue/Svelte apps.
  Also triggers for WebRTC peer-to-peer, y-webrtc, y-websocket, shared awareness,
  or building any multi-user real-time feature.
---

# Yjs - Real-Time Collaboration Skill

Build multiplayer, conflict-free collaborative applications using Yjs CRDT library.

## What is Yjs?

```
Yjs = CRDT (Conflict-free Replicated Data Type)
- Offline-first
- Conflict-free by design
- Works P2P or via server
- Framework agnostic
```

## Core Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client A  │────▶│   Server    │◀────│   Client B  │
│   Yjs Doc   │◀────│  y-websocket│────▶│   Yjs Doc   │
└─────────────┘     └─────────────┘     └─────────────┘
       │                                      │
       ▼                                      ▼
┌─────────────┐                        ┌─────────────┐
│ Local State │◀───Sync Updates──────▶│ Local State │
│  (Same)     │◀───Sync Updates──────▶│   (Same)    │
└─────────────┘                        └─────────────┘
```

## Quick Start

```bash
npm install yjs
npm install y-websocket   # Server sync
npm install y-webrtc       # P2P sync
```

### Basic Setup

```javascript
import * as Y from 'yjs';

// Create document
const ydoc = new Y.Doc();

// Get shared type
const ytext = ydoc.getText('myText');

// Observe changes
ytext.observe((event) => {
  console.log('Changes:', event.delta);
});

// Make changes
ytext.insert(0, 'Hello');
ytext.delete(0, 5);
```

## Shared Data Types

### Y.Text (Rich Text)

```javascript
const ytext = ydoc.getText('editor');

// Insert with attributes
ytext.insert(0, 'Bold text', { bold: true });

// Get content
const content = ytext.toString();

// Use with Monaco/Codemirror
import { MonacoBinding } from 'y-monaco';
const binding = new MonacoBinding(
  ytext,
  editor.getModel(),
  new Set([editor]),
  ydoc.awareness
);
```

### Y.Map (Key-Value)

```javascript
const ymap = ydoc.getMap('user');

// Set values
ymap.set('name', 'Alice');
ymap.set('color', '#ff0000');

// Get values
const name = ymap.get('name');

// Observe changes
ymap.observe((event) => {
  event.changes.keys.forEach((change, key) => {
    if (change.action === 'add') console.log(`${key} added`);
    if (change.action === 'update') console.log(`${key} updated`);
    if (change.action === === 'delete') console.log(`${key} deleted`);
  });
});

// Use as React state
import { useYMap } from 'y-react-hooks';

function UserProfile() {
  const [map] = useYMap(ymap);
  return <div>{map.get('name')}</div>;
}
```

### Y.Array (Lists)

```javascript
const yarray = ydoc.getArray('items');

// Add items
yarray.push(['item1', 'item2']);
yarray.insert(0, ['first']);

// Remove
yarray.delete(0, 1);

// Observe
yarray.observe((event) => {
  event.changes.delta.forEach((op) => {
    if (op.retain) console.log(`Retain: ${op.retain}`);
    if (op.insert) console.log(`Insert:`, op.insert);
    if (op.delete) console.log(`Delete: ${op.delete}`);
  });
});

// Use as array
const items = yarray.toArray();
```

### Y.Doc (Nested)

```javascript
const ydoc = new Y.Doc();

// Nested structure
const notes = ydoc.getArray('notes');
const note = new Y.Map();
note.set('title', 'My Note');
note.set('content', 'Note content');
notes.push([note]);

// Deep observe
ymap.observeDeep((events) => {
  events.forEach(event => {
    console.log('Deep change:', event.path);
  });
});
```

## Providers

### WebSocket Provider (Recommended)

```javascript
import { WebsocketProvider } from 'y-websocket';

// Server setup
import { WebSocketServer } from 'ws';
import { setupWSConnection } from 'y-websocket/bin/utils';

const wss = new WebSocketServer({ port: 1234 });
wss.on('connection', (ws, req) => {
  setupWSConnection(ws, req);
});

// Client setup
const ydoc = new Y.Doc();
const provider = new WebsocketProvider(
  'wss://your-server.com',
  'my-room',
  ydoc
);

// Connection status
provider.on('status', ({ status }) => {
  console.log(status); // 'connecting' | 'connected' | 'disconnected'
});

// Awareness (cursors, presence)
provider.awareness.setLocalState({
  user: { name: 'Alice', color: '#ff0000' },
  cursor: { line: 5, ch: 10 }
});
```

### WebRTC Provider (P2P)

```javascript
import { WebrtcProvider } from 'y-webrtc';

// P2P without server
const provider = new WebrtcProvider('my-room', ydoc, {
  signaling: ['wss://signaling.yjs.dev'],  // Optional signaling server
  password: null,  // Optional room password
  maxConns: 20,    // Max peers
  filterBcConns: true
});

// Easier signaling (requires server)
const provider = new WebrtcProvider('my-room', ydoc);
```

### IndexedDB (Persistence)

```javascript
import { IndexeddbPersistence } from 'y-indexeddb';

const persistence = new IndexeddbPersistence('my-doc', ydoc);

persistence.on('synced', () => {
  console.log('Loaded from IndexedDB');
});

// Combine with network
const provider = new WebsocketProvider('wss://server.com', 'my-doc', ydoc);
const persistence = new IndexeddbPersistence('my-doc', ydoc);

// Provider with persistence
const provider = new WebsocketProvider('wss://server.com', 'my-doc', ydoc, {
  persistence: {
    bindState: async (ydoc, dir) => {
      // Load
    },
    writeState: async (ydoc, dir) => {
      // Save
    }
  }
});
```

## Awareness (Presence)

### User Cursors & Selection

```javascript
// Set local user info
provider.awareness.setLocalStateField('user', {
  name: 'Alice',
  color: '#ff0000',
  avatar: '/avatar.png'
});

// Set cursor position
provider.awareness.setLocalStateField('cursor', {
  index: editor.getCursorIndex()
});

// Listen to all users
provider.awareness.on('change', () => {
  const states = provider.awareness.getStates();
  
  states.forEach((state, clientId) => {
    if (clientId === provider.awareness.clientID) return;
    
    const { user, cursor } = state;
    if (cursor) {
      renderCursor(user, cursor);
    }
  });
});

// Remove on disconnect
provider.awareness.setLocalState(null);
```

### Selection Ranges

```javascript
// Share text selection
provider.awareness.setLocalStateField('selection', {
  anchor: editor.getAnchorIndex(),
  head: editor.getHeadIndex()
});

// Render other users' selections
provider.awareness.on('change', () => {
  const states = provider.awareness.getStates();
  
  states.forEach((state, clientId) => {
    if (state.selection) {
      renderSelection(clientId, state.user.color, state.selection);
    }
  });
});
```

## React Integration

### y-react Hooks

```bash
npm install y-react
npm install y-indexeddb
```

```jsx
import { useEffect, useState } from 'react';
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';
import { useYMap, useYArray, useYText } from 'y-react-hooks';

// Full setup component
function CollaborationProvider({ roomId, children }) {
  const [connected, setConnected] = useState(false);
  
  useEffect(() => {
    const ydoc = new Y.Doc();
    const provider = new WebsocketProvider(
      'wss://demos.yjs.dev',
      roomId,
      ydoc
    );
    
    provider.on('status', ({ status }) => {
      setConnected(status === 'connected');
    });
    
    return () => {
      provider.destroy();
      ydoc.destroy();
    };
  }, [roomId]);
  
  return children;
}

// Using shared types
function Editor() {
  const ytext = useYText('content');
  const [value, setValue] = useState('');
  
  useEffect(() => {
    setValue(ytext.toString());
    
    const observer = () => setValue(ytext.toString());
    ytext.observe(observer);
    
    return () => ytext.unobserve(observer);
  }, [ytext]);
  
  const handleChange = (e) => {
    const ytext = Y.doc.getText('content');
    ytext.delete(0, ytext.length);
    ytext.insert(0, e.target.value);
  };
  
  return <textarea value={value} onChange={handleChange} />;
}

// Collaborative cursor component
function UserCursors() {
  const awareness = useAwareness();
  
  if (!awareness) return null;
  
  return (
    <>
      {Array.from(awareness.getStates()).map(([id, state]) => (
        state.user && state.cursor && (
          <div
            key={id}
            style={{
              position: 'absolute',
              left: state.cursor.x,
              top: state.cursor.y,
              color: state.user.color
            }}
          >
            {state.user.name}
          </div>
        )
      ))}
    </>
  );
}
```

### With Quill/Monaco

```jsx
// Monaco + Yjs
import { MonacoBinding } from 'y-monaco';
import { useEffect, useRef } from 'react';

function CollaborativeEditor() {
  const editorRef = useRef();
  
  useEffect(() => {
    const ydoc = new Y.Doc();
    const provider = new WebsocketProvider(
      'wss://demos.yjs.dev',
      'monco-demo',
      ydoc
    );
    
    const ytext = ydoc.getText('monaco');
    
    if (editorRef.current) {
      new MonacoBinding(
        ytext,
        editorRef.current.getModel(),
        new Set([editorRef.current]),
        provider.awareness
      );
    }
    
    return () => {
      provider.destroy();
      ydoc.destroy();
    };
  }, []);
  
  return <Editor ref={editorRef} />;
}
```

## Canvas Collaboration

```jsx
import { useEffect, useRef } from 'react';
import * as Y from 'yjs';
import { WebrtcProvider } from 'y-webrtc';

function CollaborativeCanvas({ roomId }) {
  const canvasRef = useRef();
  const ymap = useRef(new Y.Doc().getMap('canvas'));
  
  useEffect(() => {
    const provider = new WebrtcProvider(roomId, ymap.current.doc);
    const ctx = canvasRef.current.getContext('2d');
    
    // Share drawing operations
    ymap.current.observe((event) => {
      event.changes.keys.forEach((change, key) => {
        if (change.action === 'add' || change.action === 'update') {
          const data = ymap.current.get(key);
          renderStroke(ctx, data);
        }
      });
    });
    
    // Handle drawing
    const handleDraw = (e) => {
      const rect = canvasRef.current.getBoundingClientRect();
      const x = e.clientX - rect.left;
      const y = e.clientY - rect.top;
      
      const id = Date.now().toString();
      ymap.current.set(id, { x, y, color: '#000', width: 2 });
    };
    
    canvasRef.current.addEventListener('mousedown', handleDraw);
    
    return () => {
      provider.destroy();
    };
  }, [roomId]);
  
  return <canvas ref={canvasRef} />;
}
```

## Server Setup

### Node.js WebSocket Server

```javascript
// server.js
const { WebSocketServer } = require('ws');
const { setupWSConnection } = require('y-websocket/bin/utils');

const wss = new WebSocketServer({ port: 1234 });

wss.on('connection', (ws, req) => {
  setupWSConnection(ws, req);
});

console.log('Yjs WebSocket server running on ws://localhost:1234');
```

### With Redis (Scaling)

```javascript
// server-scaled.js
const { WebSocketServer } = require('ws');
const { RedisAdapter } = require('y-redis');
const { setupWSConnection } = require('y-websocket/bin/utils');

const wss = new WebSocketServer({ server });

const redis = new RedisAdapter({
  connection: { host: 'localhost', port: 6379 }
});

wss.on('connection', (ws, req) => {
  setupWSConnection(ws, req, { docName: req.url.slice(1) });
});

// All docs synced via Redis
```

### Express + Socket.IO Alternative

```javascript
// Using socket.io
const { Server } = require('socket.io');
const Y = require('yjs');

const io = new Server(3000);
const docs = new Map();

io.on('connection', (socket) => {
  const ydoc = new Y.Doc();
  docs.set(socket.id, ydoc);
  
  socket.on('sync', (data) => {
    Y.applyUpdate(ydoc, new Uint8Array(data));
  });
  
  ydoc.on('update', (update) => {
    socket.emit('update', Array.from(update));
  });
  
  socket.on('update', (update) => {
    Y.applyUpdate(ydoc, new Uint8Array(update));
    socket.broadcast.emit('update', update);
  });
});
```

## Offline Support

```javascript
const ydoc = new Y.Doc();
const provider = new WebsocketProvider('wss://server.com', 'room', ydoc);
const persistence = new IndexeddbPersistence('room-id', ydoc);

provider.on('sync', (isSynced) => {
  console.log('Synced with server:', isSynced);
});

// Handle offline changes
ydoc.on('update', (update, origin) => {
  if (origin !== provider && !provider.synced) {
    // Queued for sync
  }
});

// Merge on reconnect
provider.on('sync', (isSynced) => {
  if (isSynced) {
    console.log('All changes synced');
  }
});
```

## Best Practices

### Performance

```javascript
// Batch updates
ydoc.transact(() => {
  for (let i = 0; i < 1000; i++) {
    yarray.push([i]);
  }
});  // Single update instead of 1000

// Use Y.Map for structured data
// Use Y.Array for lists
// Avoid deeply nested structures

// Debounce awareness updates
let cursorTimeout;
provider.awareness.setLocalStateField('cursor', cursor);
clearTimeout(cursorTimeout);
cursorTimeout = setTimeout(() => {
  provider.awareness.setLocalStateField('cursor', cursor);
}, 50);
```

### Undo/Redo

```javascript
import { Y.UndoManager } from 'yjs';

const undoManager = new UndoManager(ytext, {
  trackedOrigins: new Set([null]),
  captureTimeout: 500
});

// Listen to undo/redo
undoManager.on('stack-item-added', ({ stackItem }) => {
  console.log('Undo item added');
});

// Trigger undo/redo
undoManager.undo();
undoManager.redo();
```

## Resources

- [Yjs Docs](https://docs.yjs.dev/)
- [Yjs Ecosystem](https://github.com/yjs/yjs)
- [y-websocket](https://github.com/yjs/y-websocket)
- [y-webrtc](https://github.com/yjs/y-webrtc)
- [y-indexeddb](https://github.com/yjs/y-indexeddb)
- [Collaborative Editor Demo](https://demos.yjs.dev/)
