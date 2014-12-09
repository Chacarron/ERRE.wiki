Para la implementacion de la actualizacion del tablero en varios jugadores usamos la funcion 
tracker.autorun de manera parecida a como se usa en el codigo de Alien Invasion

Tracker.autorun(function(){
    var current_game = Session.get("current_game");

    // The server will publish a different Messages collection to the
    // client, including only messages of current_game
    Meteor.subscribe("messages_current_game", current_game);

    // The server will publish a different Matches collection to the
    // client, including only matches of current_game
    Meteor.subscribe("matches_current_game", current_game);
});

con la diferencia que en este caso nuestro reactivo va a ser un find y no un get que se actualizara