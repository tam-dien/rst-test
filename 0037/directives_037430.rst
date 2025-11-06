.. file-id: 37430
.. generated: 2025-11-06T03:45:07.821326Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 120px
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 480px

.. separator: 7

.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. code-block:: json

    { "k": "v" }
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 8

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. figure:: /images/fig_85.png
    :align: center
    :width: 50%

    Demo figure.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 480px

.. separator: 5

.. image:: /images/example_5.png
    :alt: icon
    :align: left
    :width: 50%

.. separator: 7

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_85.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_44.png
    :align: right
    :width: 50%

    Sample caption.

.. separator: 1

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 240px
.. figure:: /images/fig_85.png
    :align: right
    :width: 240px

    Sample caption.
.. note::

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 2

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_24.png
    :align: left
    :width: 240px

    Demo figure.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. figure:: /images/fig_35.png
    :align: left
    :width: 480px

    Demo figure.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
