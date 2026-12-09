# Build Your Own AI Travel Agent with Apple Foundation Models

![AI Travel Agent](/Images/AI%20Travel%20Agent%20Workshop%20Banner.png)

Welcome to the Apple Foundation Models workshop! In this workshop, you will learn how to build intelligent iOS applications using SwiftUI, Apple's on-device large language model, external tools, and intelligent routing.

## HelloTravel

Throughout this workshop, we will build **HelloTravel**, an AI travel assistant capable of understanding user requests, making decisions, and interacting with external APIs.

The application will allow users to:

- Search for flights using natural language.
- Find hotels based on their travel preferences.
- Get recommendations for restaurants, cafes, and local attractions.
- Ask follow-up questions to gather missing information.
- View structured responses directly in a SwiftUI interface.
- Receive streaming responses for a more responsive user experience.

## What You Will Learn

- Architecting intelligent SwiftUI applications
- Working with Apple's Foundation Models framework
- Managing conversations using `LanguageModelSession`
- Providing domain specific instructions
- Implementing tool calling and integrating external APIs
- Generating structured responses using `@Generable`
- Working with Dynamic Profiles
- Creating separate Profiles for flights, hotels, and local guides
- Understanding and classifying user intent
- Integrating OpenAI's decision model for intelligent routing
- Streaming responses in SwiftUI

## Application Architecture

HelloTravel uses separate Profiles to handle different types of travel requests. Each Profile is equipped with its own instructions and tools.

OpenAI's decision model is responsible for classifying the user's intent and routing the request to the appropriate Profile.

Apple's Foundation Models framework is then responsible for processing the request, interacting with the available tools, and generating responses.

## Example Prompts

- Find me affordable flights from Houston to New York.
- Find hotels in Chicago for my upcoming trip.
- Recommend some Italian restaurants in Rome.
- What are some popular attractions in Berlin?
- Where can I find good coffee in Seattle?

## Requirements

- Mac with Xcode 27 or later
- Apple Intelligence compatible iPhone or iPad running iOS 27 or later
- Apple Intelligence enabled
- Basic knowledge of Swift and SwiftUI
- Basic familiarity with Apple's Foundation Models framework
- OpenAI API credentials for intelligent routing

## Workshop Details

- **Date:** December 11, 2026
- **Time:** 11:00 AM to 2:00 PM CST
- **Duration:** 3 hours
- **Format:** Live online via Zoom
- **Registration:** https://luma.com/p0zd8jpt

## Workshop Outcome

By the end of this workshop, you will have built a working AI travel assistant and gained the knowledge to architect and implement intelligent agents in your own iOS applications.

The goal is to move beyond applications that simply generate responses and start building applications that can understand requests, make decisions, and take action.

## Resources 
- [Foundation Models Official Documentation](https://developer.apple.com/documentation/foundationmodels)
- [OpenAI Decision Models](https://developers.openai.com/api/docs/guides/decisions)
- [Starter Project](/TravelApp-Starter.zip)
- [Final Project](/TravelApp-Final.zip)

## Additional Resources

- [Apple Foundation Models Documentation](https://developer.apple.com/documentation/foundationmodels)
- [AzamSharp School](https://azamsharp.school)
- [SwiftUI Architecture Book](https://azamsharp.school/swiftui-architecture-book.html)
- [AzamSharp YouTube Channel](https://www.youtube.com/@azamsharp)

## Instructor

**Mohammad Azam**

Software developer, educator, author, and founder of AzamSharp School.

Happy coding!