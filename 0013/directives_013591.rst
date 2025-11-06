.. file-id: 13591
.. generated: 2025-11-06T03:45:03.422511Z

Directive Stress Suite
======================

.. code-block:: bash

    echo hello

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. code-block:: python

    print('hello')

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. code-block:: python

    print('hello')
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 50%

.. separator: 4

.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 480px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 120px
.. figure:: /images/fig_68.png
    :align: left
    :width: 120px

    Performance case.
.. code-block:: python

    print('hello')
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

