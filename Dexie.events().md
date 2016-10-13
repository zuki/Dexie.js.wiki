Create a set of events

### Sample

    function Car() {
        this.on = Dexie.Events(this, "move", "stop", "crash");
    }

    Car.prototype.move = function() {
        this.on.move.fire();
    }

    var car = new Car();
    car.on('move', function() {
        alert ("Oh, it's moving!");
    });
    car.move();

