# Use the official .NET 10 SDK image for building
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Copy the project file and restore dependencies
COPY ["acrdockerapi.csproj", "./"]
RUN dotnet restore "acrdockerapi.csproj"

# Copy the rest of the application code
COPY . .

# Build the application
RUN dotnet build "acrdockerapi.csproj" -c Release -o /app/build

# Publish the application
FROM build AS publish
RUN dotnet publish "acrdockerapi.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Use the official .NET 10 runtime image for running
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

# Copy the published application from the publish stage
COPY --from=publish /app/publish .

# Set the entry point
ENTRYPOINT ["dotnet", "acrdockerapi.dll"]
