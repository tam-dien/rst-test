.. file-id: 9342
.. generated: 2025-11-06T03:45:02.654925Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 50%
.. admonition:: Note

    Curabitur sodales ligula in libero.

.. separator: 9

.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 50%
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. code-block:: json

    { "k": "v" }
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. figure:: /images/fig_56.png
    :align: left
    :width: 480px

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. figure:: /images/fig_40.png
    :align: right
    :width: 480px

    Sample caption.
.. image:: /images/example_1.png
    :alt: example
    :align: right
    :width: 75%

.. separator: 10

.. code-block:: yaml

    key: value
.. code-block:: json

    { "k": "v" }
.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 240px
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_97.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.

.. separator: 7

.. code-block:: text

    console.log("hello")

.. separator: 4

.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 75%
.. XXX::
