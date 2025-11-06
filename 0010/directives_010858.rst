.. file-id: 10858
.. generated: 2025-11-06T03:45:02.950137Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. code-block:: bash

    echo hello
.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')

.. separator: 4

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_57.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 120px
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_67.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: python

    print('hello')
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: bash

    echo hello
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 480px

.. separator: 5

.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 75%
.. image:: /images/y.png
