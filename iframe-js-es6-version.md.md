```js

$(document).ready(() => {
  $(".iframe").responsiveIframes({
    openMessage: "Full screen",
    closeMessage: "Close full screen",
  });
});

($ => {
  $.responsiveIframes = function (el, options) {
    const self = this;

    // Access to jQuery and DOM versions of element
    self.$el = $(el);
    self.el = el;

    // Add a reverse reference to the DOM object
    self.$el.data("responsiveIframes", self);

    self.init = () => {
      self.options = $.extend({}, $.responsiveIframes.defaultOptions, options);

      // wrap iframe
      const iframeSrc = self.$el
        .find("iframe")
        .wrap('<div class="iframe-content" />')
        .attr("src");

      //generate header
      const header =
        `<div class="iframe-header"><a href="${iframeSrc}" class="iframe-trigger">${self.options.openMessage}</a></div>`;

      const trigger = self.$el.prepend(header).find(".iframe-trigger");

      // click event
      $(trigger).click(function (e) {
        e.preventDefault();

        const $this = $(this);
        const $html = $("html");
        const isFullScreen = $html.hasClass("iframe-full-screen");

        const message = isFullScreen
          ? self.options.openMessage
          : self.options.closeMessage;

        $this.text(message);

        if (isFullScreen) {
          self.$el.removeClass("iframe-active");
          $html.removeClass("iframe-full-screen");
          setTimeout(() => {
            $(window).scrollTop($this.data("iframe-scroll-position"));
          }, 1);
        } else {
          $this.data("iframe-scroll-position", $(window).scrollTop());
          self.$el.addClass("iframe-active");
          $html.addClass("iframe-full-screen");
        }
      });
    };

    // Run initializer
    self.init();
  };

  $.responsiveIframes.defaultOptions = {
    openMessage: "Full screen",
    closeMessage: "Close",
  };

  $.fn.responsiveIframes = function (options) {
    return this.each(function () {
      new $.responsiveIframes(this, options);
    });
  };
})(jQuery);

```