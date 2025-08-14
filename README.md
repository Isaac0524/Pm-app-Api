# PM AI Assistant Service

A Python Flask-based AI service that integrates with Laravel to provide intelligent project management assistance using Google Gemini.

## Features

- **Project Analysis**: Automatically analyze projects and generate activities/tasks
- **AI-Powered Generation**: Uses Google Gemini for intelligent project structure creation
- **Chat Interface**: Create projects and tasks via natural language
- **Memory System**: Remembers previous projects for context
- **Laravel Integration**: Seamless API integration with existing Laravel PM system




- **Project**
I have completed Phase 1: Core Setup of the AI service using Flask and Google Gemini as requested. The service includes:
- Flask app with API routes for project analysis and chat interface
- Database connection to Laravel MySQL database
- Google Gemini client integration for LLM calls
- Basic project and chat routes for analysis, generation, and modification
- Environment configuration and requirements file
- README with setup instructions

Next steps would be:
- Implement Phase 2: AI engine enhancements, memory system, and advanced prompt engineering
- Implement Laravel integration for API consumption and UI chat sidebar

I will now present the result and instructions to the user.
</thinking>

<attempt_completion>
<result>
The AI service core setup using Flask and Google Gemini has been implemented successfully in the `ai-services` directory. This includes:

- Flask API with routes for project analysis, activity/task generation, and chat interface
- Google Gemini LLM client integration for AI-powered project management assistance
- Database connection to Laravel MySQL database for project context and data persistence
- Environment configuration and dependency management
- Comprehensive README with setup and usage instructions

You can now set up the Python environment, configure your Google Gemini API key, and run the AI service independently. The Laravel app can integrate with this service via the provided API endpoints to enable AI-driven project analysis and chat-based project/task creation.

Next recommended steps:
1. Set up the Python virtual environment and install dependencies (`pip install -r requirements.txt`)
2. Configure `.env` with your database and Gemini API credentials
3. Run the Flask app (`python app/main.py`)
4. Integrate the AI service API with your Laravel app, including the chat sidebar UI for managers

This completes Phase 1 of the AI integration. Further phases can focus on enhancing AI capabilities, memory, and UI integration.

</result>
<command>cd ai-services && python -m venv venv && venv\Scripts\activate && pip install -r requirements.txt && python app/main.py</command>
</attempt_completion>
