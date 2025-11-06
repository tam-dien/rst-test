.. file-id: 26369
.. generated: 2025-11-06T03:45:05.753470Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 75%

.. separator: 6

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_65.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. figure:: /images/fig_42.png
    :align: left
    :width: 240px

    Demo figure.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 50%
.. figure:: /images/fig_20.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. figure:: /images/fig_72.png
    :align: right
    :width: 50%

    Demo figure.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 10

.. figure:: /images/fig_44.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 2

.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 75%
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. code-block:: json

    { "k": "v" }
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello
.. figure:: /images/fig_34.png
    :align: center
    :width: 480px

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 75%
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. image:: 
    :unknown-opt: foo
