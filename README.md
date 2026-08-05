# Advanced Booking Platform Backend Project Plan

## Project Overview

A scalable monolithic Booking SaaS platform built with NestJS and
TypeScript.

The platform supports multiple booking business types:

- Airbnb/property rentals
- Hotels and rooms
- Doctors and appointments
- Salons and services
- Trainers and sessions

Core idea:

**Host owns resources → resources have availability → users create
bookings → platform manages payments and subscriptions.**

## Stack

- Backend: NestJS + TypeScript
- Database: PostgreSQL
- ORM: TypeORM
- Cache: Redis
- Queue: BullMQ
- Authentication: JWT + Refresh Tokens
- Storage: Firebase Storage
- API Docs: Swagger
- Deployment: Docker

# Roles

## User

- Search resources
- Create bookings
- Pay
- Review
- Cancel bookings
- Manage profile

## Host

- Create business profile
- Manage resources
- Manage availability
- Receive bookings
- Subscribe monthly
- View analytics

## Admin

- Manage users
- Approve hosts
- Manage subscriptions
- View reports
- View platform analytics

# Core Modules

- auth
- users
- profiles
- hosts
- subscriptions
- resources
- bookings
- payments
- reviews
- favorites
- notifications
- analytics
- admin
