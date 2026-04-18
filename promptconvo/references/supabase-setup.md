# Supabase Integration for React Native CLI

## When to Use Supabase

Use Supabase when the app needs:
- User authentication (email, Google, Apple, phone)
- Cloud database (PostgreSQL)
- File storage (images, documents)
- Real-time subscriptions
- Edge Functions (serverless API)

---

## Setup via Supabase MCP

### Check MCP Availability

Before starting, check if Supabase MCP tools are available by attempting:
```
mcp__supabase__list_projects
```

### If MCP is Available

Use these tools in order:

1. **List existing projects**:
   ```
   mcp__supabase__list_projects
   ```

2. **Create project** (if needed):
   ```
   mcp__supabase__create_project
   ```
   - Ask user which organization
   - Ask user preferred region (closest to target users)
   - Confirm cost before proceeding

3. **Create tables** from data model:
   ```
   mcp__supabase__apply_migration
   ```

4. **Set up RLS policies**:
   ```
   mcp__supabase__apply_migration
   ```

5. **Get project credentials**:
   ```
   mcp__supabase__get_project_url
   mcp__supabase__get_publishable_keys
   ```

### If MCP is NOT Available

Guide user manually:

```
Step 1: Go to https://supabase.com
Step 2: Click "Start your project" (free tier available)
Step 3: Sign up with GitHub or email
Step 4: Click "New project"
Step 5: Fill in:
        - Project name: [AppName]
        - Database password: (generate strong password, SAVE IT)
        - Region: (closest to your users)
Step 6: Wait for project to initialize (~2 minutes)
Step 7: Go to Settings > API
Step 8: Copy:
        - Project URL → save as SUPABASE_URL
        - anon public key → save as SUPABASE_ANON_KEY
Step 9: Add both to your .env file
```

To install Supabase MCP for Claude Code:
```
Add to your Claude Code MCP settings:
{
  "supabase": {
    "command": "npx",
    "args": ["-y", "@anthropic-ai/mcp-server-supabase"]
  }
}
```

---

## React Native Client Setup

### Install Dependencies
```bash
npm install @supabase/supabase-js react-native-url-polyfill @react-native-async-storage/async-storage
```

### Create Supabase Client (src/services/supabase.ts)
```typescript
import 'react-native-url-polyfill/auto';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { createClient } from '@supabase/supabase-js';
import Config from 'react-native-config';

const supabaseUrl = Config.SUPABASE_URL!;
const supabaseAnonKey = Config.SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: AsyncStorage,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
});
```

---

## Authentication

### Email/Password Auth Service (src/services/auth.ts)
```typescript
import { supabase } from './supabase';

export const authService = {
  signUp: async (email: string, password: string) => {
    const { data, error } = await supabase.auth.signUp({ email, password });
    if (error) throw error;
    return data;
  },

  signIn: async (email: string, password: string) => {
    const { data, error } = await supabase.auth.signInWithPassword({ email, password });
    if (error) throw error;
    return data;
  },

  signOut: async () => {
    const { error } = await supabase.auth.signOut();
    if (error) throw error;
  },

  resetPassword: async (email: string) => {
    const { error } = await supabase.auth.resetPasswordForEmail(email);
    if (error) throw error;
  },

  getSession: async () => {
    const { data, error } = await supabase.auth.getSession();
    if (error) throw error;
    return data.session;
  },

  onAuthStateChange: (callback: (session: any) => void) => {
    return supabase.auth.onAuthStateChange((_event, session) => {
      callback(session);
    });
  },
};
```

### Auth State Listener (in App.tsx or providers.tsx)
```typescript
import { useEffect } from 'react';
import { authService } from '@services/auth';
import { useAuthStore } from '@stores/useAuthStore';

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const setUser = useAuthStore(state => state.setUser);

  useEffect(() => {
    // Check existing session
    authService.getSession().then(session => {
      setUser(session?.user ?? null);
    });

    // Listen for auth changes
    const { data: { subscription } } = authService.onAuthStateChange(session => {
      setUser(session?.user ?? null);
    });

    return () => subscription.unsubscribe();
  }, []);

  return <>{children}</>;
}
```

---

## Database Operations

### SQL Migration Template

When creating tables via MCP or SQL editor:

```sql
-- Enable Row Level Security
ALTER TABLE [table_name] ENABLE ROW LEVEL SECURITY;

-- Example: Users profile table
CREATE TABLE IF NOT EXISTS profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  full_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy: Users can read own profile
CREATE POLICY "Users can read own profile"
  ON profiles FOR SELECT
  USING (auth.uid() = id);

-- RLS Policy: Users can update own profile
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

-- RLS Policy: Users can insert own profile
CREATE POLICY "Users can insert own profile"
  ON profiles FOR INSERT
  WITH CHECK (auth.uid() = id);

-- Auto-create profile on signup (trigger)
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, full_name)
  VALUES (NEW.id, NEW.raw_user_meta_data->>'full_name');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE OR REPLACE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION handle_new_user();
```

### CRUD Service Template (src/services/[entity].ts)
```typescript
import { supabase } from './supabase';
import { Entity } from '@types/entity';

export const entityService = {
  getAll: async (): Promise<Entity[]> => {
    const { data, error } = await supabase
      .from('entities')
      .select('*')
      .order('created_at', { ascending: false });
    if (error) throw error;
    return data;
  },

  getById: async (id: string): Promise<Entity> => {
    const { data, error } = await supabase
      .from('entities')
      .select('*')
      .eq('id', id)
      .single();
    if (error) throw error;
    return data;
  },

  create: async (entity: Omit<Entity, 'id' | 'created_at' | 'updated_at'>): Promise<Entity> => {
    const { data, error } = await supabase
      .from('entities')
      .insert(entity)
      .select()
      .single();
    if (error) throw error;
    return data;
  },

  update: async (id: string, updates: Partial<Entity>): Promise<Entity> => {
    const { data, error } = await supabase
      .from('entities')
      .update({ ...updates, updated_at: new Date().toISOString() })
      .eq('id', id)
      .select()
      .single();
    if (error) throw error;
    return data;
  },

  delete: async (id: string): Promise<void> => {
    const { error } = await supabase
      .from('entities')
      .delete()
      .eq('id', id);
    if (error) throw error;
  },
};
```

---

## File Storage

### Upload Image
```typescript
import { supabase } from './supabase';

export const uploadImage = async (
  bucket: string,
  path: string,
  file: { uri: string; type: string; name: string }
) => {
  const formData = new FormData();
  formData.append('file', file as any);

  const { data, error } = await supabase.storage
    .from(bucket)
    .upload(path, formData, {
      contentType: file.type,
      upsert: true,
    });

  if (error) throw error;

  const { data: urlData } = supabase.storage
    .from(bucket)
    .getPublicUrl(data.path);

  return urlData.publicUrl;
};
```

### Storage Bucket Setup (via MCP or Dashboard)
```sql
-- Create storage bucket
INSERT INTO storage.buckets (id, name, public)
VALUES ('avatars', 'avatars', true);

-- RLS for storage
CREATE POLICY "Users can upload own avatar"
  ON storage.objects FOR INSERT
  WITH CHECK (
    bucket_id = 'avatars'
    AND auth.uid()::text = (storage.foldername(name))[1]
  );
```

---

## Security Checklist

```
[ ] RLS enabled on ALL tables
[ ] Policies cover SELECT, INSERT, UPDATE, DELETE
[ ] No tables without policies (check via Supabase MCP get_advisors)
[ ] .env file is git-ignored
[ ] Anon key (not service key) used in client
[ ] Service key NEVER in client code
[ ] File upload paths scoped to user ID
```

Run security check:
```
mcp__supabase__get_advisors (type: "security")
```
