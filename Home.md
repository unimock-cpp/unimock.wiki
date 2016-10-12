Welcome to the Unimock wiki!

This wiki is currently under construction so until we have added a set of examples here, we recommend to take a look at the example in `examples/ChefRobot/Main.cc` to see how an interface mock is prepared. Following is a simple Hello World example.

```cpp
#include <string>
#include <iostream>
#include "unimock/Mock.hh"
#include "unimock/ResultSetFactory.hh"

class ISpeaker
{
public:
   virtual ~ISpeaker() {}
   virtual void say( const std::string& line ) = 0;
};

class SpeakerMock : public unimock::Mock<ISpeaker>
{
public:
   void say( const std::string& line ) override
      { call( &ISpeaker::say, line ); }
};

void broadcastMessage( ISpeaker& speaker )
{
   speaker.say( "Hello World!" );
}

void ensure( bool condition )
{
   if( !condition )
      std::cout << "Test failed!" << std::endl;
}

int main()
{
   // Given:
   SpeakerMock speakerMock;
   // Optional stub.
   speakerMock.override( &ISpeaker::say,
      []( const std::string& line ) { std::cout << line << std::endl; } );

   // When:
   broadcastMessage( speakerMock );

   // Then:
   auto resultSet = makeResultSet( speakerMock, &ISpeaker::say );
   ensure( resultSet.size() == 1 );
   ensure( resultSet.get<0, std::string>() == "Hello World!" );

   return 0;
}
```

