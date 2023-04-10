Welcome to the EasyMapper wiki!

            TestClassTarget tt= new TestClassTarget();
            TestClassSource ts = new TestClassSource() {

                Id = Guid.NewGuid().ToString(),
                Age = 15,
                Classroom = "A",
                Name = "ilker",
                Surname = "yesillkaya",
                BirthDate = DateTime.Now
            };

            EasyDealer.Map<TestClassTarget>(tt, ts);