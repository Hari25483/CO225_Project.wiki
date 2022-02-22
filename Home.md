<html>
<!--This example uses the default bootstrap stylesheet-->
 <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css"
          integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">
<!--provides a full-width container that can expand or collapse based on the size of viewport-->
<div class="container-fluid">
    <div class="row">
        <div class="col-md-2 col-sm-12 col-xs-12">
            <nav id="navbar">
                <h3>Technical Documentation</h3>
                <!--content stacking for smaller screens-->
                <ul class="nav nav-pills nav-stacked">
                 <!--internal linking to the respective sections-->
                    <a class="nav-link" href="#Introduction" rel="internal">
                        <li>Introduction</li>
                    </a>
                    <a class="nav-link" href="#What_you_should_already_know" rel="internal">
                        <li>What you should already know</li>
                    </a>
                    <a class="nav-link" href="#About_Topic" rel="internal">
                        <li>About the topic</li>
                    </a>
                    <a class="nav-link" href="#Topic_1" rel="internal">
                        <li>Topic 1</li>
                    </a>
                    <a class="nav-link" href="#Topic_2" rel="internal">
                        <li>Topic 2</li>
                    </a>
                 </ul>
            </nav>
        </div>
        <div class="col-md-10 col-sm-12 col-xs-12">
            <main id="main-doc">
                <section class="main-section" id="Introduction" >
                 <!--basic styling for the headings, better practice to do the same in a css file as the styling is same for all headers-->
                    <h3 style = "background: black; color: white">Introduction</h3>
                    <article>
                    <p>A cryptocurrency, crypto-currency, or crypto is a digital currency designed to work as a medium of exchange through a computer network that is not reliant on any central authority, such as a government or bank, to uphold or maintain it. This auction application is an evironment where users can bid for any availble crypto currencies in the auction. This will be a source which can have more than 1000 crypto currencies in the auction itself where the base price of the currency will be universal at the transaction time. This application mainly focuses on connecting buyers and sellers through auctions of more than 1000 different cryptocurrencies with their base price starting from the actual value at the buying time, and it increases as bidding goes on. Users can bid for different currencies at the same time here.
                   </article>
                </section>
                <section class="main-section" id="What_you_should_already_know">
                    <h3 style = "background: black; color: white">What you should already know</h3>
                    <article>
                        <p>Background information before getting into the topic:</p>
<!--creating list using html-->
                        <li>Some list content</li>
                        <li>Prerequisites.</li>
                        <li>Workings and assumptions</li>
                        <p>Any other content to be covered before learning this topic</p>
                        </artice>
                </section>
                <section class="main-section" id="About_Topic">
                    <h3 style = "background: black; color: white">About topic</h3>
                    <article>
                        <p>More lines about the topic. For example, how the basic functionality works, features etc...</p>
                        <p>
                        Technical documentation should be thorough and to the point
                        </p>
                        <p>
                        Write about features, comparisons with other languages etc
                        </p>
                    </article>
                </section>
                <section class="main-section" id="Topic_1">
                    <h3 style = "background: black; color: white">Tech Stack</h3>
                    <article>
                        <h4>Front End</h4>
                          <li>Android Studio </li><br>
                        <h4>Back End</h4>
                         <li>Java</li><br>
                        <li>Spring Boot </li><br>
                        <li>Heroku </li><br>
                        <h4>Database</h4>
                        <li>Cloud Firestore</li> <br>
                        
                        <code>This would come in a different color and font indicating lines of code
                        </code>
                    </article>
                </section>
                <section class="main-section" id="Topic_2">
                    <h3 style = "background: black; color: white">Topic 2</h3>
                    <p>
Another topic about the main topic, for example, if the topic is Java, this could be variables or data types in Java
                    </p>
                </section>
            </main>
        </div>
    </div>
</div>
</html>