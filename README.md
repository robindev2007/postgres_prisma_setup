---
title: Prisma Beginner Guide (Why & When to Use What)
---

# Prisma Beginner Guide (Why & When to Use What)

This guide explains **what each Prisma command does, why it exists, and when to use it** in a real project.

---

# 🧠 Basic Idea of Prisma
Prisma is an **ORM (Object Relational Mapper)**. It helps you:
- Talk to a database using JavaScript/TypeScript
- Avoid writing raw SQL most of the time
- Keep database structure safe and consistent

---

# ⚙️ 1. Setup Phase

## `npx prisma init`
### Why?
Creates the basic Prisma setup in your project.

### What it does:
- Creates `prisma/schema.prisma`
- Creates `.env` file for database URL

### When to use:
Only once when starting a new project

---

# 🧱 2. Database Structure (Schema Sync)

## `npx prisma db push`
### Why?
Quickly sync your schema to database without migrations.

### When to use:
- Fast development/testing
- Small projects or prototypes

⚠️ Not ideal for production

---

## `npx prisma db pull`
### Why?
Pulls existing database structure into Prisma.

### When to use:
- You already have a database
- You want Prisma to auto-generate schema

---

# 🔁 3. Migrations (Professional Way)

## `npx prisma migrate dev --name init`
### Why?
Creates safe version history of database changes.

### What it does:
- Creates migration files
- Applies them to database

### When to use:
Real projects (recommended way), anytime schema changes

---

## `npx prisma migrate deploy`
### Why?
Runs existing migrations in production.

### When to use:
Production server / CI-CD pipelines

---

## `npx prisma migrate reset`
### Why?
Resets database completely.

### When to use:
Development only, when DB is broken

⚠️ Deletes all data

---

# ⚙️ 4. Generate Prisma Client

## `npx prisma generate`
### Why?
Creates code used to talk to the database.

### When to use:
After schema changes or migrations

---

# 🧪 5. Visual Database Tool

## `npx prisma studio`
### Why?
UI to view/edit database data.

### When to use:
Debugging, testing, checking data

---

# 🌱 6. Seeding Data

## `npx prisma db seed`
### Why?
Adds initial/sample data.

### When to use:
Demo data or fresh setup

---

# 🧠 SIMPLE RULES

- New project → init
- Quick testing → db push
- Real project → migrate dev
- Broken DB → migrate reset
- After schema change → generate
- View data → studio
- Existing DB → db pull

---

# 🚀 Mental Model
Schema → migrate/db push  
Code → generate  
View → studio  
Setup → init  

---

# 🎯 Final Advice
Use migrations for real projects, not db push.
Always run generate after schema changes.
