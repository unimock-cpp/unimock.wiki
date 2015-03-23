Welcome to the Unimock wiki!

This wiki is currently under construction so until we have added a set of examples, we recommend to take a look at the unit test file `test/MockTest.cc` to see how an interface mock is prepared. Following is a simple Hello World example.

```cpp
    #include <string>
    #include <iostream>
    #include "unimock/Mock.hh"
    #include "unimock/ResultSet.hh"

    class ISpeaker
    {
    public:
       virtual ~ISpeaker() {}
       virtual void say( const std::string& line ) = 0;
    };

    class SpeakerMock : public unimock::Mock<ISpeaker>
    {
    public:
       virtual void say( const std::string& line )
          { call( &ISpeaker::say, line ); }
    };

    void broadcastMessage( ISpeaker& speaker )
    {
       speaker.say( "Hello World!" );
    }

    void require( bool condition )
    {
       if( !condition )
          std::cout << "Test failed!" << std::endl;
    }

    int main()
    {
       // Given:
       SpeakerMock speakerMock;
       // Optional stub.
       speakerMock.set( &ISpeaker::say,
          []( const std::string& line ) { std::cout << line << std::endl; } );

       // When:
       broadcastMessage( speakerMock );

       // Then:
       auto resultSet = makeResultSet( speakerMock.find( &ISpeaker::say ) );
       require( resultSet.size() == 1 );
       require( resultSet.get<0, std::string>() == "Hello World!" );

       return 0;
    }
```
